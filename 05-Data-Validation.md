## Schema Validation
This application uses **hapi/joi** schema validation before any documents are created in the database
## Scheduling Validation
This application uses a custom **Scheduling Middleware** to validate that scheduled **Rental Pickup Unavailability** does not overlap nor commit any logical scheduling errors; such as a start date-time beginning after an end date-time. View the **Pickup Unavailability Validation Middleware** file in the code, or its page in the [application documentation]()