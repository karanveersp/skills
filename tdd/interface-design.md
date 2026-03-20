# Interface Design for Testability

Good interfaces make testing natural:

1. **Accept dependencies, don't create them**

   ```fsharp
   // Testable - dependency injected
   let processOrder order paymentGateway =
     // use paymentGateway

   // Hard to test - creates dependency internally
   let processOrder order =
     let gateway = StripeGateway()
     // use gateway
   ```

2. **Return results, don't produce side effects**

   ```fsharp
   // Testable - pure function returns value
   let calculateDiscount cart : Discount =
     // return computed discount

   // Hard to test - modifies input in-place
   let applyDiscount cart : unit =
     cart.total <- cart.total - discount
   ```

3. **Use immutable data and pure functions**

   ```fsharp
   // Testable - pure, no side effects
   let updateUser user newName =
     { user with name = newName }

   // Hard to test - mutates object
   let updateUser (user: User) newName =
     user.name <- newName
   ```

4. **Small surface area**
   - Fewer functions = fewer tests needed
   - Fewer parameters = simpler test setup
   
   ```fsharp
   // Better interface
   let submitOrder order : Result<OrderId, Error> =
     // handle everything

   // Scattered interface - test burden multiplied
   let validateOrder order : bool = ...
   let preauthorizePayment order : PaymentToken = ...
   let createInvoice order : Invoice = ...
   let sendConfirmation order : unit = ...
   // Each step a separate function to test
   ```
