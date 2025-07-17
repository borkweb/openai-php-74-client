# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Testing
- `composer test` - Run all tests (lint, types, unit tests)
- `composer test:unit` - Run Pest unit tests
- `composer test:unit -- --filter "test name"` - Run specific test
- `composer test:lint` - Check code style with Pint
- `composer test:types` - Run PHPStan static analysis
- `composer test:type-coverage` - Check type coverage (must be 100%)

### Code Quality
- `composer lint` - Fix code style issues with Pint
- `vendor/bin/phpstan analyse src/` - Run PHPStan on specific files

### Local Development
- PHP 8.2+ is required
- Install dependencies: `composer install`
- Tests support both Pest v3 and v4

## Architecture Overview

This is a **resource-based PHP client** for the OpenAI API. Each API endpoint is represented as a resource class.

### Core Structure
- **Entry Points**: 
  - `OpenAI::client($apiKey)` - Simple initialization
  - `OpenAI::factory()` - Advanced configuration with builder pattern
- **Client**: Central access point that instantiates all resource classes
- **Resources**: Each maps to an OpenAI API endpoint (e.g., `Chat`, `Audio`, `Images`)
- **Responses**: Value objects for each API response with array access support
- **Transporters**: PSR-18 compliant HTTP layer

### Key Patterns

1. **Adding New Endpoints**:
   - Create resource class in `src/Resources/`
   - Add corresponding response classes in `src/Responses/`
   - Add method to `Client.php` and `ClientContract`
   - Create tests in `tests/Resources/` and `tests/Responses/`
   - Add fixtures in `tests/Fixtures/`

2. **Response Objects**:
   - All responses extend from base response classes
   - Implement `ArrayAccess` and `Contracts\ResponseContract`
   - Include `MetaInformation` for headers/rate limits
   - Use `readonly` properties and proper type declarations

3. **Testing**:
   - Use `ClientFake` for unit tests without API calls
   - Create fixtures for all response types
   - Maintain 100% type coverage
   - Follow existing test patterns in `tests/`

4. **Type Safety**:
   - All parameters must be properly typed
   - Use enums from `src/Enums/` for constants
   - PHPStan is set to max level - no errors allowed
   - Value objects in `src/ValueObjects/` for complex types

### Code Standards

- **PHP 8.2+ features**: Use modern PHP features like readonly properties, enums
- **PSR compliance**: PSR-4 autoloading, PSR-18 HTTP client, PSR-7 messages
- **Immutability**: Response objects and value objects should be immutable
- **No magic**: Explicit over implicit, avoid magic methods except ArrayAccess
- **Streaming**: Support streaming responses via `CreateStreamedResponse` classes