# Types and Models Reference

## Model Definitions

### Basic Model
```typescript
import { ApiProperty } from '@nestjs/swagger';

export class CreateCatDto {
  @ApiProperty()
  name: string;

  @ApiProperty()
  age: number;

  @ApiProperty()
  breed: string;
}
```

### Property Options
```typescript
@ApiProperty({
  description: 'The age of a cat',
  minimum: 1,
  default: 1,
  example: 5,
})
age: number;
```

### Optional Properties
```typescript
@ApiPropertyOptional()
nickname?: string;

// Or
@ApiProperty({ required: false })
nickname?: string;
```

### Arrays
```typescript
@ApiProperty({ type: [String] })
names: string[];

// Or
@ApiProperty({ isArray: true, type: String })
names: string[];
```

### Enums
```typescript
export enum UserRole {
  Admin = 'Admin',
  Moderator = 'Moderator',
  User = 'User',
}

@ApiProperty({ enum: UserRole })
role: UserRole;

// With enumName for reusable schema
@ApiProperty({ enum: CatBreed, enumName: 'CatBreed' })
breed: CatBreed;
```

### Enum Arrays
```typescript
@ApiProperty({ enum: ['Admin', 'Moderator', 'User'], isArray: true })
roles: string[];
```

### Circular Dependencies
```typescript
@ApiProperty({ type: () => Node })
node: Node;
```

### Property Examples

Single example:
```typescript
@ApiProperty({
  example: 'persian',
})
breed: string;
```

Multiple examples:
```typescript
@ApiProperty({
  examples: {
    Persian: { value: 'persian' },
    Tabby: { value: 'tabby' },
    Siamese: { value: 'siamese' },
  },
})
breed: string;
```

## Raw Definitions

### Nested Arrays
```typescript
@ApiProperty({
  type: 'array',
  items: {
    type: 'array',
    items: {
      type: 'number',
    },
  },
})
coords: number[][];
```

### Raw Objects
```typescript
@ApiProperty({
  type: 'object',
  properties: {
    name: {
      type: 'string',
      example: 'Error'
    },
    status: {
      type: 'number',
      example: 400
    }
  },
  required: ['name', 'status']
})
rawDefinition: Record<string, any>;
```

### Body Schema
```typescript
@ApiBody({
  schema: {
    type: 'array',
    items: {
      type: 'array',
      items: {
        type: 'number',
      },
    },
  },
})
async create(@Body() coords: number[][]) {}
```

## Extra Models

### Using Decorator
```typescript
@ApiExtraModels(ExtraModel)
export class CreateCatDto {}
```

### Using Document Options
```typescript
const documentFactory = () =>
  SwaggerModule.createDocument(app, options, {
    extraModels: [ExtraModel],
  });
```

### Schema References
```typescript
import { getSchemaPath } from '@nestjs/swagger';

'application/vnd.api+json': {
  schema: { $ref: getSchemaPath(ExtraModel) },
}
```

## Polymorphic Types

### oneOf, anyOf, allOf
```typescript
@ApiProperty({
  oneOf: [
    { $ref: getSchemaPath(Cat) },
    { $ref: getSchemaPath(Dog) },
  ],
})
pet: Cat | Dog;
```

### Polymorphic Arrays
```typescript
type Pet = Cat | Dog;

@ApiProperty({
  type: 'array',
  items: {
    oneOf: [
      { $ref: getSchemaPath(Cat) },
      { $ref: getSchemaPath(Dog) },
    ],
  },
})
pets: Pet[];
```

## Schema Name and Description

```typescript
@ApiSchema({ name: 'CreateCatRequest' })
class CreateCatDto {}

@ApiSchema({ description: 'Description of the CreateCatDto schema' })
class CreateCatDto {}
```

## Generic Responses

### Basic Pattern
```typescript
export class PaginatedDto<TData> {
  @ApiProperty()
  total: number;

  @ApiProperty()
  limit: number;

  @ApiProperty()
  offset: number;

  results: TData[];
}
```

### Using Generic Response
```typescript
@ApiOkResponse({
  schema: {
    allOf: [
      { $ref: getSchemaPath(PaginatedDto) },
      {
        properties: {
          results: {
            type: 'array',
            items: { $ref: getSchemaPath(CatDto) },
          },
        },
      },
    ],
  },
})
async findAll(): Promise<PaginatedDto<CatDto>> {}
```

### Custom Generic Decorator
```typescript
import { Type, applyDecorators } from '@nestjs/common';
import { ApiExtraModels, ApiOkResponse, getSchemaPath } from '@nestjs/swagger';

export const ApiPaginatedResponse = <TModel extends Type<any>>(
  model: TModel,
) => {
  return applyDecorators(
    ApiExtraModels(PaginatedDto, model),
    ApiOkResponse({
      schema: {
        title: `PaginatedResponseOf${model.name}`,
        allOf: [
          { $ref: getSchemaPath(PaginatedDto) },
          {
            properties: {
              results: {
                type: 'array',
                items: { $ref: getSchemaPath(model) },
              },
            },
          },
        ],
      },
    }),
  );
};

// Usage
@ApiPaginatedResponse(CatDto)
async findAll(): Promise<PaginatedDto<CatDto>> {}
```

## File Upload DTOs

### Single File
```typescript
class FileUploadDto {
  @ApiProperty({ type: 'string', format: 'binary' })
  file: any;
}
```

### Multiple Files
```typescript
class FilesUploadDto {
  @ApiProperty({ type: 'array', items: { type: 'string', format: 'binary' } })
  files: any[];
}
```
