# Design Philosophy:
This application was designed with SOLID principles to keep it easy to adjust, extend, test, and scale. It was built with [**NestJS**](https://docs.nestjs.com/),"an out-of-the-box application architecture which allows developers and teams to create highly testable, scalable, loosely coupled, and easily maintainable applications. The architecture is heavily inspired by Angular".

- [**Modules**](https://docs.nestjs.com/modules#modules): Modular injection based design
- [**TypeScript**](https://www.typescriptlang.org/): Type system and OOP with classes
- [**Providers**](https://docs.nestjs.com/providers): Injectable services, repositories, factories, utilities, etc.
- [**Configuration**](https://docs.nestjs.com/techniques/configuration): Nested configuration objects for grouping related configuration settings; e.g. database config, API config, etc.
- [**Exception Filters**](https://docs.nestjs.com/exception-filters#exception-filters): Error Handling and Http Exception Filters
- [**Pipes**](https://docs.nestjs.com/pipes): Transform and validate request input data before passing to handlers
- Guards: Authorization of JWT
- Middleware: processing request and data
- CacheManager: built in cache manager
- ServeStaticModule: server a front-end application
- Testing: Jest e2e and unit testing