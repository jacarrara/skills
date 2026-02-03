# CLI Plugin Reference

The Swagger CLI plugin automatically generates decorators to reduce boilerplate.

## Benefits

The plugin automatically:
- Annotates all DTO properties with `@ApiProperty` unless `@ApiHideProperty` is used
- Sets `required` based on question mark (`name?: string` → `required: false`)
- Sets `type` or `enum` based on TypeScript type
- Sets `default` based on assigned default value
- Sets validation rules from `class-validator` decorators (if `classValidatorShim` is true)
- Adds response decorators to endpoints
- Generates descriptions from comments (if `introspectComments` is true)
- Generates example values from comments (if `introspectComments` is true)

## File Naming Requirements

Files must have one of these suffixes to be analyzed:
- `.dto.ts`
- `.entity.ts`

Or configure custom suffixes with `dtoFileNameSuffix` option.

## Before/After Plugin

### Without Plugin
```typescript
export class CreateUserDto {
  @ApiProperty()
  email: string;

  @ApiProperty()
  password: string;

  @ApiProperty({ enum: RoleEnum, default: [], isArray: true })
  roles: RoleEnum[] = [];

  @ApiProperty({ required: false, default: true })
  isEnabled?: boolean = true;
}
```

### With Plugin
```typescript
export class CreateUserDto {
  email: string;
  password: string;
  roles: RoleEnum[] = [];
  isEnabled?: boolean = true;
}
```

## Setup

### Basic Configuration

Edit `nest-cli.json`:

```json
{
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "plugins": ["@nestjs/swagger"]
  }
}
```

### With Options

```json
{
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "plugins": [
      {
        "name": "@nestjs/swagger",
        "options": {
          "classValidatorShim": true,
          "introspectComments": true,
          "skipAutoHttpCode": false
        }
      }
    ]
  }
}
```

## Plugin Options

| Option | Default | Description |
|--------|---------|-------------|
| `dtoFileNameSuffix` | `['.dto.ts', '.entity.ts']` | DTO file suffixes to analyze |
| `controllerFileNameSuffix` | `'.controller.ts'` | Controller file suffixes |
| `classValidatorShim` | `true` | Reuse class-validator decorators in schema |
| `dtoKeyOfComment` | `'description'` | Property key for comment text in `ApiProperty` |
| `controllerKeyOfComment` | `'summary'` | Property key for comment text in `ApiOperation` |
| `introspectComments` | `false` | Generate descriptions/examples from comments |
| `skipAutoHttpCode` | `false` | Disable automatic `@HttpCode()` addition |
| `esmCompatible` | `false` | Resolve ESM syntax errors |

## Comments Introspection

When `introspectComments: true`, extract descriptions and examples from comments.

### Property Comments
```typescript
/**
 * A list of user's roles
 * @example ['admin']
 */
roles: RoleEnum[] = [];
```

Equivalent to:
```typescript
@ApiProperty({
  description: `A list of user's roles`,
  example: ['admin'],
})
roles: RoleEnum[] = [];
```

### Controller Comments
```typescript
/**
 * Create some resource
 */
@Post()
create() {}
```

Equivalent to:
```typescript
@ApiOperation({ summary: "Create some resource" })
@Post()
create() {}
```

### Advanced Controller Comments
```typescript
/**
 * Create a new cat
 *
 * @remarks This operation allows you to create a new cat.
 *
 * @deprecated
 * @throws {500} Something went wrong.
 * @throws {400} Bad Request.
 */
@Post()
async create(): Promise<Cat> {}
```

## SWC Builder

### Standard Setup
```bash
nest start -b swc --type-check
```

### Monorepo Setup
```bash
npx ts-node src/generate-metadata.ts
# OR
npx ts-node apps/{YOUR_APP}/src/generate-metadata.ts
```

Load metadata in main.ts:
```typescript
import metadata from './metadata'; // auto-generated file

await SwaggerModule.loadPluginMetadata(metadata);
const document = SwaggerModule.createDocument(app, config);
```

## Integration with ts-jest

Create transformer file (e.g., `test/swagger-transformer.js`):

```javascript
const transformer = require('@nestjs/swagger/plugin');

module.exports.name = 'nestjs-swagger-transformer';
module.exports.version = 1;

module.exports.factory = (cs) => {
  return transformer.before(
    {
      // @nestjs/swagger/plugin options (can be empty)
    },
    cs.program, // "cs.tsCompiler.program" for older versions
  );
};
```

### Jest <29 Configuration

In `jest-e2e.json`:
```json
{
  "globals": {
    "ts-jest": {
      "astTransformers": {
        "before": ["<path to transformer file>"]
      }
    }
  }
}
```

### Jest >=29 Configuration

In `jest-e2e.json`:
```json
{
  "transform": {
    "^.+\\.(t|j)s$": [
      "ts-jest",
      {
        "astTransformers": {
          "before": ["<path to transformer file>"]
        }
      }
    ]
  }
}
```

## Troubleshooting

### Clear Jest Cache
```bash
npx jest --clearCache
```

### Manual Cache Removal
```bash
# Find cache directory
npx jest --showConfig | grep cache

# Remove cache
rm -rf /tmp/jest_rs
```

## Webpack Integration

For custom webpack configuration:
```javascript
getCustomTransformers: (program: any) => ({
  before: [require('@nestjs/swagger/plugin').before({}, program)]
}),
```

## Important Notes

- Delete `/dist` folder after updating plugin options
- Plugin derives decorators from TypeScript types, but runtime validation still requires class-validator decorators
- When using mapped types (PartialType, PickType, etc.), import from `@nestjs/swagger`, not `@nestjs/mapped-types`
- Plugin overrides can be set explicitly with `@ApiProperty()`
