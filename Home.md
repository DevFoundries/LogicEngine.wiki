# LogicEngine #
## Abstract ##
LogicEngine will run arbitrary pieces of logic against a given model. This provides a clear separation between your data and your logic. This is currently being used in a wide variety of applications:
- Validation services
- Pricing services
- Business Logic processing

## Reasoned Example ##
Let's take a simple example; field validation

A simple field validator will take a model, compare values, and return validation messages. This works reasonably well for a limited set of rules and a small model.

The problem arises as the model grows and the business rules increase. Increasing complex conditional logic arises in ever growing procedural methods.
