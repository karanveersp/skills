---
name: fsharp-test-fixtures
description: Create flexible test data in F# using anonymous records and partial types. Use when you need to create test fixtures with only essential properties or need to pass intentionally incomplete data to functions.
---

# Create Flexible Test Data in F#

## Why anonymous records and partial types?

In F# tests, we shouldn't need type assertions. Instead, use **anonymous records** and **record update syntax** to create test fixtures with only the properties you care about.

**Test code only.** Apply the same rigor as production code, but with more flexibility in test setup.

Benefits:

- No type assertions needed
- Only specify required test properties
- Compiler ensures type safety
- Clear intent about what matters in the test

## Key F# patterns

For tests requiring partial data, use these idiomatic approaches:

## Migration patterns

### 1. Anonymous Records for Partial Data

When you only need specific properties, use an anonymous record. This is the F# way to avoid creating full records for tests.

Before (incorrect approach with casting):

```fsharp
type Request = {
  body: RequestBody
  headers: Map<string, string>
  cookies: Map<string, string>
}

[<Fact>]
let ``gets user by id`` () =
  let req = {
    body = { id = "123" }
    headers = Map.empty
    cookies = Map.empty
  }
  getUser req |> should equal expectedResult
```

After (using anonymous record):

```fsharp
[<Fact>]
let ``gets user by id`` () =
  let req = {| body = {| id = "123" |} |}
  getUser req |> should equal expectedResult
```

### 2. Record Update Syntax for Minimal Changes

Use record update syntax (`with`) when you need a full record but only want to override a few fields:

Before (creating full records):

```fsharp
let defaultRequest = {
  body = { id = ""; userId = "" }
  headers = Map.empty
  cookies = Map.empty
  timeout = 30000
}

[<Fact>]
let ``handles timeout`` () =
  let req = { defaultRequest with body = { defaultRequest.body with id = "123" } }
  getUser req |> should equal expectedResult
```

After (clear intent):

```fsharp
let defaultRequest = {
  body = { id = ""; userId = "" }
  headers = Map.empty
  cookies = Map.empty
  timeout = 30000
}

[<Fact>]
let ``handles timeout`` () =
  let req = { defaultRequest with body.id = "123" }
  getUser req |> should equal expectedResult
```

### 3. Builder Pattern for Complex Test Fixtures

For heavily nested or large objects, use the builder pattern idiomatically:

```fsharp
type RequestBuilder = {
  body: RequestBody option
  headers: Map<string, string>
  cookies: Map<string, string>
}

let defaultBuilder = {
  body = None
  headers = Map.empty
  cookies = Map.empty
}

let withBodyId id builder =
  { builder with body = Some { id = id; userId = "" } }

let build builder =
  {
    body = builder.body |> Option.defaultValue { id = ""; userId = "" }
    headers = builder.headers
    cookies = builder.cookies
  }

[<Fact>]
let ``gets user by id`` () =
  let req =
    defaultBuilder
    |> withBodyId "123"
    |> build

  getUser req |> should equal expectedResult
```
