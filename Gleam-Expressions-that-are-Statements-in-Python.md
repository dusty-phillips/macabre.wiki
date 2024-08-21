The biggest complication is that gleam supports multi-line expressions, but
Python supports only single line expressions.

Definition: An **expression** is something that can be assigned to a value, a
**statement** is a top-level execution that does not have a result.

This means that certain python constructs cannot be returned
as expressions:

- `match` (`case` in gleam)
- `def` (`fn` in gleam)
- `<scopes>` (blocks in gleam don't have an analog in python; they could map to
  `if True:` or `def myScope:... myScope() or similar`, but none of those are
  expressions)

It is easy enough to map the glance expressions to python statements, but they
cannot simply be dumped into the location of the expression.

The basic problem is that expressions can be arbitrarily nested in both
languages. But statements can't be. Consider this gleam expression:

```gleam
let x = case call_some_function(arg, arg) {
   "arm" -> call_one()
   "arm2" -> call_two()
}
```

At the end of this, x has the value of the result of `call_one()` or `call_two()`.

The subject of the `case` expression is a call expression. The `case`
expression itself evaluates to some value that gets assigned to x.

The `match` statement in Python behaves very similar to `case`, but it would
idiomatically be more like this:

```python
match call_some_function(arg, arg):
    case arm:
        x = call_one()
    case arm2:
        x = call_two()
```

We could unwrap a statement that is an Assignment followed by a Case to create
the above custom flow quite easily, but then it won't work in other case
situations. For example, this is also valid gleam:

```gleam
wrap_with(case call_me() {
  "arm" -> case call_me_too() {
    "inner_arm" -> ...
    "other_arm" -> ...
  }
  "arm2" -> case call_them() {
    "something" -> ...
    _ -> ...
  }
})
```

If it's not obvious, this calls three different functions, in this order:

- First, `call_me()` is called and the returned value is evaluated according to
  the case expression
- Then either `call_me_too` or `call_them` is called, depending which arm matched
- finally, the result of that call is passed to `wrap_with`

Note that the top-level expression (the call to `wrap_with`) is both an
expression and a statement; in gleam, any expression can be a valid statement.
(There are actually only three statement types in Glance: `Assignment`, `Use`, and
`Expression`).

One idiomatic way to write the above in Python is:

```python
match call_me():
    case "arm":
        match call_me_too():
            case "inner_arm":
                wrap_with("inner_arm")
            case "other_arm":
                wrap_with("other_arm")
    case "arm2":
        match call_them():
            case "something":
                wrap_with(...)
            case _:
                wrap_with(...)
```

So one plan that comes to mind is that whenever we encounter a case expression,
we somehow store the expression that has been created so far and "walk up" to
the top level statement. We create a new match statement at that level, then
"inject" the expression that we stored in all of the most nested arms.

I'm not 100% certain this would work, but my intuition believes that it is
possible to do it deterministically. Keeping track of nested case statements
would require some ingenuity, and there would be a lot of state that needs
to be carried forward, but I _think_ it is possible.

The other solution I've imagined is to inject statements before each statement
that contains a case (or block or function) statement, and structure these
statements such that they can be invoked as expressions inside the original
expression. This feels easier to reason about, but my intuition is not
confident it will always do the right thing.

For example, a case statement can be compiled to a python function, and calling
that function is legitimately an expression that can be injected into whatever
expression it is evaluating.

Consider the trivial case example first:

```gleam
let x = case call_some_function(arg, arg2) {
   "arm" -> call_one()
   "arm2" -> call_two()
}
```

This can compile to the following code:

```python
def match_it_1(value):
    match value:
        case "arm":
            return call_one()
        case "arm2":
            return call_two()

let x = match_it_1(call_some_function(arg, arg2))
```

It's pretty clear how to generate this in some kind of two-pass over each statement;
in pass one we generate the function statement and in pass 2 we generate the
expression part.

Does this work with nested cases?

```gleam
wrap_with(case call_me() {
  "arm" -> case call_me_too() {
    "inner_arm" -> ...
    "other_arm" -> ...
  }
  "arm2" -> case call_them() {
    "something" -> ...
    _ -> ...
  }
})
```

```python
def match_it_1(value):
    match value:
        case "inner_arm":
            return ...
        case "other_arm":
            return ...

def match_it_2(value):
    match value:
        case "something":
            return ...
        case _:
            return ...


def match_it_3(value):
    match value:
        case "arm":
            return match_it_1(call_me_too())
        case "arm2":
            return match_it_2(call_them())

wrap_with(match_it_1(call_me))
```

This code would also work, but I am developing concerns. What if `call_them` accepts an
argument?

```gleam
let x = case call_some_function(arg, arg2) {
   "arm" -> call_one(arg)
   "arm2" -> call_two(arg2)
}
```

Now the python would be:

```python
def match_it_1(value):
    match value:
        case "arm":
            return call_one(arg)
        case "arm2":
            return call_two(arg2)

x = match_it_1(call_some_function(arg, arg2))
```

Though this might look like it doesn't work, it's actually fine. Remember, this
is executed in a scope, e.g a function call. The gleam example accepts `arg`
and `arg2`, but it doesn't show where they are defined. The point is, both
arguments are defined before `match_it_1` is defined, so they are in scope
inside the `match_it_1` function.

Brett points out [here](https://opensource.snarky.ca/Gleam+back-end#Functions)
that closures in Gleam are fundamentally different from closures in Python;
gleam closures close over the _value_ whereas python closures close over the _name_:

Consider this python:

```python
>>> x = 1
>>> def foo():
...     print(x)
...
>>> foo()
1
>>> x = 2
>>> foo()
2
```

You might think we're ok because gleam values are immutable, but names
can be reused/shadowed:

```gleam
pub fn main() -> Nil {
  let x = "1"
  let foo = fn() { io.println(x) }
  foo()
  let x = "2"
  foo()
  io.println(x)
}
```

This is valid gleam. Both calls to `foo()` output `1`, but the naive compilation
to python would reuse the latest `x`.

By itself, this situation is weird enough that I'd be comfortable ignoring it
for while. (An obvious solution is to rename variables whenever they get
shadowed in Python, though our transformer doesn't have anything near enough
context to do this right now).

But what about this scenario:

```gleam
let x = case call_some_function(arg, arg2) {
   #("arm", some_var) -> call_one(some_var)
   #("arm2", _) -> call_two()
}
```

The python for this would be:

```python
def match_it_1(value):
      match value:
        case ("arm", some_var):
            return call_one(some_var)
        case ("arm2", value):
            return call_two()

let x = match_it_1(call_some_function(arg, arg2))
```

I was worried `some_var` wouldn't be in scope but it looks ok. What about local scope?

```gleam
let x = case call_some_function(arg, arg2) {
   #("arm", some_var) -> {
    let i = 3
    case some_var {
      2 -> call_one(i)
      _ -> call_two()
    }
  }
   #("arm2", _) -> call_two()
}
```

This is silly code to write, but it is possible, and there are lots of
legitimate situations where this is possible. The naive python would be:

```python
def match_it_1(value):
    match value:
        case 2:
            return call_one(i) # Where does i come from?
        case _:
            return call_two()

def match_it_2(value):
      match value:
          case ("arm", some_var):
              i = 3
              return call_one(some_var)
          case ("arm2", value):
              return call_two()

x = match_it_2(call_some_function(arg, arg2))
```

It might be possible to work around this by e.g. passing `locals` into the
generated `match_it` functions, but this feels like not the right solution.
