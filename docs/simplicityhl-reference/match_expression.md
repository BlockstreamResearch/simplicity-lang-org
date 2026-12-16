# Match Expression

A match expression conditionally executes code branches.
Which branch is executed depends on the input to the match expression.

```simplicityhl
let result: u32 = match f(42) {
    Left(x: u32) => x,
    Right(x: u16) => jet::left_pad_low_16_32(x),
};
```

In the above example, the output of the function call `f(42)` is matched.
`f` returns an output of type `Either<u32, u16>`.
If `f(42)` returns a value that matches the pattern `Left(x: u32)`, then the first match arm is executed.
This arm returns the value `x`.
Alternatively, if `f(42)` returns a value that matches the pattern `Right(x: u16)`, then the second match arm is executed.
This arm extends the 16-bit number `x` to a 32-bit number by padding its left with zeroes.
Because of type constraints, the output of `f` must match one of these two patterns.
The whole match expression returns a value of type `u32`, from one of the two arms.

## Explicit typing

In [SimplicityHL](../glossary.md#simplicityhl), the types of variables inside match arms must **always** be written.
This is different from Rust, which has better type inference.

## Pattern matching

There is limited support for pattern matching inside match expressions.

Boolean values can be matched.
The Boolean match expression is the replacement for an "if-then-else" in SimplicityHL.

```simplicityhl
let bit_flip: bool = match false {
    false => true,
    true => false,
};
```

Optional values can be matched.
The `Some` arm introduces a variable which must be explicitly typed.

```simplicityhl
let unwrap_or_default: u32 = match Some(42) {
    None => 0,
    Some(x: u32) => x,
};
```

Finally, `Either` values can be matched.
Again, variables that are introduced in match arms must be explicitly typed.

```simplicityhl
let map_either: u32 = match Left(1337) {
    Left(x: u32) => f(x),
    Right(y: u32) => f(y),
};
```

The match expression also supports further pattern matching, similar to Rust (SimplicityHL 0.5.0+).

```simplicityhl
let unwrap_or_default: u32 = match Some((4, 2)) {
    None => 0,
    Some((y, z): (u16, u16)) => <(u16, u16)>::into((y, z)),
};
```

This is more concise than including code to perform the deconstruction inside the match arm.
For example, the code above is a more concise alternative to this version that subsequently deconstructs the tuple `x` of type `(u16, u16)` into two integers `y` and `z` of type `u16`.

```simplicityhl
let unwrap_or_default: u32 = match Some((4, 2)) {
    None => 0,
    Some(x: (u16, u16)) => {
        let (y, z): (u16, u16) = x;
        <(u16, u16)>::into((y, z))
    }
};
```

As in a [let statement](let_statement.md#pattern-matching), a tuple pattern must have one element for each element of the tuple type. Otherwise, compilation fails with `Expected a tuple pattern with <n> elements, found <m> elements` (0.10.0+).

The match arm can also contain match expressions for further deconstruction.
For example, the sum value `x` of type `Either<u32, u32>` can be matched as either `Left(y: u32)` or `Right(z: u32)`.

```simplicityhl
let unwrap_or_default: u32 = match Some(Left(42)) {
    None => 0,
    Some(x: Either<u32, u32>) => match x {
        Left(y: u32) => y,
        Right(z: u32) => z,
    },
};
```

## Enum matching

You can match on all values of an `enum` type (0.7.0+). This requires compiling with `-Z enums`.
This is useful for *actions* at the top level of a [contract](../glossary.md#contract)'s `main()` function. Matching an `enum` lets a [witness](../glossary.md#witness) choose from among several predefined actions.

```simplicityhl
enum Action {
    Inherit(Signature),
    ColdSpend(Signature),
    HotSpend(Signature),
}

// ...

match witness::ACTION {
    Action::Inherit(sig: Signature) => inherit_spend(sig),
    Action::ColdSpend(sig: Signature) => cold_spend(sig),
    Action::HotSpend(sig: Signature) => refresh_spend(sig),
}
```

In this example, `witness::ACTION` is an object of type `Action` (with the explicit value either `Action::Inherit(sig)`, `Action::ColdSpend(sig)`, or `Action::HotSpend(sig)`). The SimplicityHL [program](../glossary.md#program) uses this value to learn which action the proposed [transaction](../glossary.md#transaction) is attempting to take, and call the appropriate function to validate the conditions for that action.

## Number of match arms

Unlike Rust, the `match` expression only allows two match arms (branches) per `match` (except for `enum` types).
For example, it isn't currently possible to match `Left(Left(x: u8))`, `Left(Right(x: u8))`, `Right(Left(x: u8))`, and `Right(Right(x: u8))` as arms of a single `match` expression.
Matching these four possibilities instead requires two nested `match` expressions.

This limitation doesn't apply to the `enum` matching described above. A `match` on an `enum` type should contain exactly one branch for each declared value of that `enum` type, regardless of how many values the `enum` type can take on.
