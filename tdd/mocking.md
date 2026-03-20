# When to Mock

Mock at **system boundaries** only:

- External APIs (payment, email, etc.)
- Databases (prefer test database when possible)
- Time/randomness
- File system
- Abstract interfaces (ILogger, IRepository)

Don't mock:

- Your own pure functions
- Internal collaborators
- Anything you control

## F# Mocking Strategies

F# offers two approaches:

### 1. **Function Parameters (Idiomatic F#)**

The most idiomatic approach in F# - pass test implementations as function parameters:

```fsharp
// Testable - dependency injected as function
let processPayment order chargeFunc =
  chargeFunc order.total

// In production
let result = processPayment order (fun amount -> stripe.charge amount)

// In tests
[<Fact>]
let ``processPayment charges correct amount`` () =
  let chargedAmount = ref 0m
  let testCharge amount = chargedAmount := amount
  
  processPayment { total = 50m } testCharge
  
  !chargedAmount |> should equal 50m
```

Benefits:
- No mocking framework needed
- Pure functions are naturally testable
- Clear about dependencies

### 2. **Interfaces with Moq (when needed)**

For .NET interop or working with existing interfaces:

```fsharp
// System boundary wrapped in interface
type IPaymentGateway =
  abstract Charge: decimal -> Async<bool>

// Using dependency injection
let processPayment order (gateway: IPaymentGateway) =
  async {
    return! gateway.Charge order.total
  }

[<Fact>]
let ``processPayment calls gateway`` () =
  let mockGateway = Mock<IPaymentGateway>()
  let charged = ref false
  
  mockGateway
    .Setup(fun x -> x.Charge It.IsAny<decimal>)
    .Returns(async { 
      charged := true
      return true 
    })
    |> ignore
  
  let result = processPayment order mockGateway.Object
  
  !charged |> should equal true
```

## Designing for Testability

At system boundaries, design interfaces that are easy to substitute:

**1. Use dependency injection with functions**

```fsharp
// Easy to substitute - function param
let logPurchase orderId logger =
  logger.Log $"Purchase: {orderId}"

// In production
logPurchase orderId Console.WriteLine

// In tests
logPurchase orderId (fun msg -> ())  // silent logger
```

**2. Prefer simple data types over complex objects**

```fsharp
// GOOD: Each function independently testable
type PaymentService = {
  getUser: UserId -> User
  chargeCard: decimal -> Card -> bool
  recordTransaction: Transaction -> unit
}

// BAD: Makes mocking complex
let paymentService = {
  execute: PaymentRequest -> Result<PaymentResponse, Error>
}
```

**3. Separate pure logic from side effects**

```fsharp
// GOOD: Pure function, easy to test
let calculateTotal items discountRate =
  items 
  |> List.sumBy (fun item -> item.price * (1m - discountRate))

[<Fact>]
let ``calculateTotal applies discount`` () =
  calculateTotal [{ price = 100m }] 0.1m |> should equal 90m

// GOOD: Side effect isolated, easy to stub
let saveOrder order saveFunc =
  let total = calculateTotal order.items order.discount
  saveFunc { order with total = total }
```
