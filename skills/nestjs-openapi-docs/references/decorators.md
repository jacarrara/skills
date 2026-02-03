# NestJS OpenAPI Decorators Reference

## Available Decorators

All OpenAPI decorators have an `Api` prefix to distinguish them from core decorators.

### Controller/Method Level Decorators

| Decorator | Level | Description |
|-----------|-------|-------------|
| `@ApiTags()` | Method / Controller | Attach controller to specific tag(s) |
| `@ApiOperation()` | Method | Define operation summary and description |
| `@ApiResponse()` | Method / Controller | Define HTTP response |
| `@ApiHeader()` | Method / Controller | Define custom headers |
| `@ApiQuery()` | Method / Controller | Define query parameters |
| `@ApiParam()` | Method / Controller | Define path parameters |
| `@ApiBody()` | Method | Define request body |
| `@ApiConsumes()` | Method / Controller | Define consumed content types |
| `@ApiProduces()` | Method / Controller | Define produced content types |
| `@ApiExcludeController()` | Controller | Exclude controller from docs |
| `@ApiExcludeEndpoint()` | Method | Exclude endpoint from docs |
| `@ApiExtension()` | Method | Add OpenAPI extension (x-*) |
| `@ApiExtraModels()` | Method / Controller | Include extra models in spec |
| `@ApiCallbacks()` | Method / Controller | Define callbacks |

### Security Decorators

| Decorator | Level | Description |
|-----------|-------|-------------|
| `@ApiBasicAuth()` | Method / Controller | Basic authentication |
| `@ApiBearerAuth()` | Method / Controller | Bearer token authentication |
| `@ApiOAuth2()` | Method / Controller | OAuth2 authentication |
| `@ApiCookieAuth()` | Method / Controller | Cookie authentication |
| `@ApiSecurity()` | Method / Controller | Custom security mechanism |

### Model Decorators

| Decorator | Level | Description |
|-----------|-------|-------------|
| `@ApiProperty()` | Model | Define model property |
| `@ApiPropertyOptional()` | Model | Define optional property |
| `@ApiHideProperty()` | Model | Hide property from docs |
| `@ApiSchema()` | Model | Define schema name/description |

## Response Decorators

### Generic Response

```typescript
@ApiResponse({ status: 201, description: 'Created', type: Cat })
@ApiResponse({ status: 403, description: 'Forbidden' })
```

### Short-hand Response Decorators

```typescript
@ApiOkResponse()                      // 200
@ApiCreatedResponse()                 // 201
@ApiAcceptedResponse()                // 202
@ApiNoContentResponse()               // 204
@ApiMovedPermanentlyResponse()        // 301
@ApiFoundResponse()                   // 302
@ApiBadRequestResponse()              // 400
@ApiUnauthorizedResponse()            // 401
@ApiForbiddenResponse()               // 403
@ApiNotFoundResponse()                // 404
@ApiMethodNotAllowedResponse()        // 405
@ApiNotAcceptableResponse()           // 406
@ApiRequestTimeoutResponse()          // 408
@ApiConflictResponse()                // 409
@ApiPreconditionFailedResponse()      // 412
@ApiPayloadTooLargeResponse()         // 413
@ApiUnsupportedMediaTypeResponse()    // 415
@ApiUnprocessableEntityResponse()     // 422
@ApiTooManyRequestsResponse()         // 429
@ApiGoneResponse()                    // 410
@ApiInternalServerErrorResponse()     // 500
@ApiNotImplementedResponse()          // 501
@ApiBadGatewayResponse()              // 502
@ApiServiceUnavailableResponse()      // 503
@ApiGatewayTimeoutResponse()          // 504
@ApiDefaultResponse()                 // default
```

## Common Patterns

### Tags
```typescript
@ApiTags('cats')
@Controller('cats')
export class CatsController {}
```

### Custom Headers
```typescript
@ApiHeader({
  name: 'X-MyHeader',
  description: 'Custom header',
})
```

### Response with Type
```typescript
@Post()
@ApiCreatedResponse({
  description: 'The record has been successfully created.',
  type: Cat,
})
async create(@Body() createCatDto: CreateCatDto): Promise<Cat> {
  return this.catsService.create(createCatDto);
}
```

### File Upload
```typescript
@UseInterceptors(FileInterceptor('file'))
@ApiConsumes('multipart/form-data')
@ApiBody({
  description: 'File upload',
  type: FileUploadDto,
})
uploadFile(@UploadedFile() file: Express.Multer.File) {}
```

### Extensions
```typescript
@ApiExtension('x-foo', { hello: 'world' })
```

### Enums in Query
```typescript
@ApiQuery({ name: 'role', enum: UserRole })
async filterByRole(@Query('role') role: UserRole = UserRole.User) {}
```
