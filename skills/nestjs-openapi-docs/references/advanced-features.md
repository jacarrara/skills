# Advanced Features Reference

## Mapped Types

Utility functions for creating type variations (import from `@nestjs/swagger`).

### PartialType
Makes all fields optional:
```typescript
import { PartialType } from '@nestjs/swagger';

export class UpdateCatDto extends PartialType(CreateCatDto) {}
```

### PickType
Picks specific properties:
```typescript
import { PickType } from '@nestjs/swagger';

export class UpdateCatAgeDto extends PickType(CreateCatDto, ['age'] as const) {}
```

### OmitType
Omits specific properties:
```typescript
import { OmitType } from '@nestjs/swagger';

export class UpdateCatDto extends OmitType(CreateCatDto, ['name'] as const) {}
```

### IntersectionType
Combines two types:
```typescript
import { IntersectionType } from '@nestjs/swagger';

export class UpdateCatDto extends IntersectionType(
  CreateCatDto,
  AdditionalCatInfo,
) {}
```

### Composition
Combine utilities:
```typescript
export class UpdateCatDto extends PartialType(
  OmitType(CreateCatDto, ['name'] as const),
) {}
```

## Security

### Basic Auth
```typescript
@ApiBasicAuth()
@Controller('cats')
export class CatsController {}

// In bootstrap
const config = new DocumentBuilder().addBasicAuth();
```

### Bearer Auth
```typescript
@ApiBearerAuth()
@Controller('cats')
export class CatsController {}

// In bootstrap
const config = new DocumentBuilder().addBearerAuth();
```

### OAuth2
```typescript
@ApiOAuth2(['pets:write'])
@Controller('cats')
export class CatsController {}

// In bootstrap
const config = new DocumentBuilder().addOAuth2();
```

### Cookie Auth
```typescript
@ApiCookieAuth()
@Controller('cats')
export class CatsController {}

// In bootstrap
const config = new DocumentBuilder().addCookieAuth('optional-session-id');
```

### Custom Security
```typescript
@ApiSecurity('basic')
@Controller('cats')
export class CatsController {}

// In bootstrap
const config = new DocumentBuilder().addSecurity('basic', {
  type: 'http',
  scheme: 'basic',
});
```

## Document Options

Configure document generation:

```typescript
export interface SwaggerDocumentOptions {
  include?: Function[];           // Modules to include
  extraModels?: Function[];        // Extra models to inspect
  ignoreGlobalPrefix?: boolean;    // Ignore global prefix
  deepScanRoutes?: boolean;        // Load routes from imported modules
  operationIdFactory?: OperationIdFactory;  // Custom operation ID
  linkNameFactory?: LinkNameFactory;        // Custom link names
  autoTagControllers?: boolean;    // Auto-generate tags (default: true)
}
```

Example:
```typescript
const options: SwaggerDocumentOptions = {
  operationIdFactory: (
    controllerKey: string,
    methodKey: string
  ) => methodKey  // Use methodKey only
};
const documentFactory = () => SwaggerModule.createDocument(app, config, options);
```

## Setup Options

Configure Swagger UI:

```typescript
export interface SwaggerCustomOptions {
  useGlobalPrefix?: boolean;       // Use global prefix (default: false)
  ui?: boolean;                    // Serve Swagger UI (default: true)
  raw?: boolean | Array<'json' | 'yaml'>;  // Serve raw definitions
  jsonDocumentUrl?: string;        // JSON endpoint path
  yamlDocumentUrl?: string;        // YAML endpoint path
  explorer?: boolean;              // Show definition selector
  swaggerOptions?: SwaggerUiOptions;
  customCss?: string;              // Custom CSS
  customCssUrl?: string | string[];
  customJs?: string | string[];
  customJsStr?: string | string[];
  customfavIcon?: string;
  customSiteTitle?: string;
  customSwaggerUiPath?: string;    // Custom UI assets path
  patchDocumentOnRequest?: (req, res, document) => OpenAPIObject;
}
```

Example:
```typescript
SwaggerModule.setup('api', app, documentFactory, {
  jsonDocumentUrl: 'swagger/json',
  customSiteTitle: 'My API Docs',
  ui: true,
  raw: ['json'],
});
```

## Global Configuration

### Global Prefix
```typescript
const document = SwaggerModule.createDocument(app, options, {
  ignoreGlobalPrefix: true,
});
```

### Global Parameters
```typescript
const config = new DocumentBuilder()
  .addGlobalParameters({
    name: 'tenantId',
    in: 'header',
  })
  .build();
```

### Global Responses
```typescript
const config = new DocumentBuilder()
  .addGlobalResponse({
    status: 500,
    description: 'Internal server error',
  })
  .build();
```

## Multiple Specifications

Serve different docs on different endpoints:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Cats API
  const catConfig = new DocumentBuilder()
    .setTitle('Cats API')
    .build();

  const catDocumentFactory = () =>
    SwaggerModule.createDocument(app, catConfig, {
      include: [CatsModule],
    });
  SwaggerModule.setup('api/cats', app, catDocumentFactory);

  // Dogs API
  const dogConfig = new DocumentBuilder()
    .setTitle('Dogs API')
    .build();

  const dogDocumentFactory = () =>
    SwaggerModule.createDocument(app, dogConfig, {
      include: [DogsModule],
    });
  SwaggerModule.setup('api/dogs', app, dogDocumentFactory);

  await app.listen(3000);
}
```

## Dropdown Explorer

Multiple specs in dropdown menu:

```typescript
SwaggerModule.setup('api', app, document, {
  explorer: true,
  swaggerOptions: {
    urls: [
      {
        name: '1. Main API',
        url: 'api/swagger.json',
      },
      {
        name: '2. Cats API',
        url: 'api/cats/swagger.json',
      },
      {
        name: '3. Dogs API',
        url: 'api/dogs/swagger.json',
      },
    ],
  },
  jsonDocumentUrl: '/api/swagger.json',
});
```

## Fastify and Helmet CSP

When using Fastify with Helmet:

```typescript
app.register(helmet, {
  contentSecurityPolicy: {
    directives: {
      defaultSrc: [`'self'`],
      styleSrc: [`'self'`, `'unsafe-inline'`],
      imgSrc: [`'self'`, 'data:', 'validator.swagger.io'],
      scriptSrc: [`'self'`, `https: 'unsafe-inline'`],
    },
  },
});

// Or disable CSP completely
app.register(helmet, {
  contentSecurityPolicy: false,
});
```
