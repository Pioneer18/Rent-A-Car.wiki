## Schema Validation
This application uses [**hapi/joi**](https://hapi.dev/) schema validation before any documents are created in the database. Hapi/joi adds an extra layer of robust validation on top of the built in [Mongoose Schema validation](https://mongoosejs.com/docs/validation.html).
## Scheduling Validation
This application uses a custom **Scheduling Middleware** to validate that scheduled **Rental Pickup Unavailability** does not overlap nor commit any logical scheduling errors; such as a start date-time beginning after an end date-time. Much like the Google calendar, events may be scheduled as close as a minute apart.
