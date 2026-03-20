# Good and Bad Tests

## Good Tests

**Integration-style**: Test through real interfaces, not mocks of internal parts.

```fsharp
[<Fact>]
let ``user can checkout with valid cart`` () =
  let cart = createCart()
  cart.Add product
  let result = checkout cart paymentMethod
  
  result.status |> should equal "confirmed"
```

Characteristics:

- Tests behavior users/callers care about
- Uses public API only
- Survives internal refactors
- Describes WHAT, not HOW
- One logical assertion per test

## Bad Tests

**Implementation-detail tests**: Coupled to internal structure.

```fsharp
// BAD: Tests implementation details via mocking
[<Fact>]
let ``checkout calls payment service`` () =
  let mockPayment = Mock<IPaymentService>()
  let svc = mockPayment.Object
  
  checkout cart svc |> ignore
  
  mockPayment.Verify (fun m -> m.Process It.IsAny<decimal>) 
    |> should equal (Times.Once())
```

Red flags:

- Mocking internal collaborators
- Testing private functions
- Asserting on call counts/order
- Test breaks when refactoring without behavior change
- Test name describes HOW not WHAT
- Verifying through external means instead of interface

```fsharp
// BAD: Bypasses interface to verify by querying database directly
[<Fact>]
let ``createUser saves to database`` () =
  createUser { name = "Alice" } |> ignore
  
  let row = query<User> "SELECT * FROM users WHERE name = ?" ["Alice"]
  row |> should not' (equal None)

// GOOD: Verifies through interface
[<Fact>]
let ``createUser makes user retrievable`` () =
  let user = createUser { name = "Alice" }
  let retrieved = getUser user.id
  
  retrieved.name |> should equal "Alice"
```
