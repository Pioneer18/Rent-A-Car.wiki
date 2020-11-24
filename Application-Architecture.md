# Design Philosophy:
This application was designed with SOLID principles to keep it easy to adjust, extend, test, and scale. It was built with [**NestJS**](https://docs.nestjs.com/),"an out-of-the-box application architecture which allows developers and teams to create highly testable, scalable, loosely coupled, and easily maintainable applications. The architecture is heavily inspired by Angular".

- [**Modules**](https://docs.nestjs.com/modules#modules): Modular injection based design
- [**TypeScript**](https://www.typescriptlang.org/): Type system and OOP with classes
- [**Providers**](https://docs.nestjs.com/providers): Injectable services, repositories, factories, utilities, etc.
- [**Configuration**](https://docs.nestjs.com/techniques/configuration): Nested configuration objects for grouping related configuration settings; e.g. database config, API config, etc.
- [**Exception Filters**](https://docs.nestjs.com/exception-filters#exception-filters): Error Handling and Http Exception Filters
- [**Pipes**](https://docs.nestjs.com/pipes): Transform and validate request input data before passing to handlers
- [**Guards**](https://docs.nestjs.com/guards): Authorize whether a given request will be handled by the route handler or not
- [**Middleware**](https://docs.nestjs.com/middleware): 
- [**Caching**](https://docs.nestjs.com/techniques/caching#caching): 
- [**Serve Static Files**](https://docs.nestjs.com/recipes/serve-static#configuration): Serve frontend static content like a Next.JS Single Page Application
- [**Testing**](https://docs.nestjs.com/fundamentals/testing#testing): Jest e2e and unit testing