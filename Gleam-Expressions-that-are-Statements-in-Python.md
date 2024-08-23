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

So it seems that for nested cases, we need nested "wrapper" functions. We know that the "called" function is going to have a return statement in it, and since it is a statement, it could totally have a function defined immediately before it. Like this:

```python
def match_it_2(value):
    match value:
        case ("arm", some_var):
            i = 3

            def match_it_1(value):
                match value:
                    case 2:
                        return call_one(i)
                    case _:
                        return call_two()

            return match_it_1(some_var)
        case ("arm2", value):
            return call_two()
```

Indeed, even this would work:

```python
def match_it_2(value):
    match value:
        case ("arm", some_var):

            def match_it_1(value):
                match value:
                    case 2:
                        return call_one(i)  # Where does i come from?
                    case _:
                        return call_two()

            i = 3
            return match_it_1(some_var)
        case ("arm2", value):
            return call_two()
```

Note that even though `i` isn't assigned until after `match_it_1` is defined, `match_it_1` is able to access the current version of that name at the time it is *called*, so we can put it immediately after the case arm.

My intuition is that something like this will work in all situations, though I haven't proven it yet. Let's look at one more example:

```gleam
  let x = case call_some_function(arg, arg2) {
    #("arm", some_var) -> {
      let i = 3
      let result = case some_var {
        2 -> call_one(i)
        _ -> call_two()
      }
      result + 5
    }
    #("arm2", _) -> call_two()
    _ -> panic
  }
```

In this one, I'm assigning the result of the inner case to a value and then returning an expression that operates on that value. How would we translate this to python with the latest nested `def` insight? Seems to be pretty simple:

```gleam
def match_it_2(value):
    match value:
        case ("arm", some_var):

            def match_it_1(value):
                match value:
                    case 2:
                        return call_one(i)  # Where does i come from?
                    case _:
                        return call_two()

            i = 3
            result = match_it_1(some_var)
            return result + 5
        case ("arm2", value):
            return call_two()
```

Even this would work:

```gleam
def match_it(value):
    match value:
        case ("arm", some_var):

            def match_it(value):
                match value:
                    case 2:
                        return call_one(i)  # Where does i come from?
                    case _:
                        return call_two()

            i = 3
            result = match_it(some_var)
            return result + 5
        case ("arm2", value):
            return call_two()
```

The difference is: I've reused the "match_it" name for two different functions. Because the functions are always nested in this structure, we don't need to give them unique names.

I am feeling some confidence that this can be generated cleanly. What would the generation steps be?

* We encounter a case expression
* We replace the entire expression with a call to a function with a known name (e.g. `__gleam_case_wrapper`) that accepts one value. The one value is the expression that was the "subjects" of the original `case`.
  * Note: Need to account for the fact that `subjects` is a list.
  * Might be able to get away with generating it as a tuple to Python, but the clauses need to account for that too.
  * Or make the function accept multiple arguments.
* We identify the nearest place to insert the new function.
  * SEE BELOW
* Whatever the result of the "case" expression was going to be assigned to is what the result of the simple function call is assigned to. It doesn't matter what gets nested there.
* Transformer inserts a new function definition at the location identified.
  * Function is named with the known name (e.g `__gleam_case_wrapper`)
  * Accepts one argument called e.g. `__gleam_case_value`  or possibly one argument per subject (debatable)
  * generates `match __gleam_case_value:` as the first line of the function
  * generates the clauses for each arm
  * a clause body is an expression. That expression is either a block (list of statements) or some other expression
      * if it is a block, generate each statement in the block and return the result of the last one, if it is returnable (we already have logic for this with other functions)
      * otherwise, return the entire expression
      * may want to add an assignment in here, as in `x = (expression)` followed by `return x`, as that *might* make nested case expressions simpler.

Just thought of one more issue, though. Consider a list of case expressions:

```gleam
  let l = [
    case 1 {
      1 -> "one"
      _ -> ""
    },
    case 2 {
      2 -> "two"
      _ -> ""
    },
  ]
```

would need to generate something like this, noting that I had to reintroduce the `_1` and `_2` names.

```python
def main():
    def match_it_1(value):
        match value:
            case 1:
                return "one"
            case _:
                return ""

    def match_it_2(value):
        match value:
            case 2:
                return "one"
            case _:
                return ""

    l = [match_it_1(1), match_it_2(2)]
```

## Identifying where to insert the new function

The generated function needs to go somewhere *before* the place where it is. Here are the possible situations I've identified:

* If this is the first "expression as statement" (e.g. case expression in all these examples, but also inline function or scoped block) we have encountered, it must go immediately before the function-level statement we are in the middle of defining.
* If we are already in a "expression as statement" function that contains a block (ie: collection of statements), it needs to go immediately before the block-level statement we are in the middle of defining.
* If we are in an expression that is not a block, I am "pretty sure" we can put it before the `return` line of the resulting definition.

## How to shoehorn this into the existing app

This is going to require a refactor because the current expression parsing code doesn't have any context on its surroundings. It accepts a glance expression and returns a python expression. With expressions potentially arbitrarily nested, I *can't* just suddenly return a python statement.

I see two broad strategies:
* For every statement in a function, parse it twice with two different expression functions. The first time, parse it to find any top-level case/function/block definitions that need to be defined and insert the functions as new statements. The second time, parse until we encounter those functions and replace the expression with a call to any nested expressions.
* Have the `expression` function return a tuple or record instead of a `python.expression`. The first element would be the expression we already return, and the second element would be "any statements that need to be injected before the current statement". This would have to be propagated up through other expressions and then we can convert `transform_statement` to return a list of statements instead of a single statement.

Both options probably require carrying some context state forward to help with giving unique names to helper functions, but I was expecting that. I think the second option is less invasive and more future-proof, so I'm tentatively choosing that one.

## Examples with fn instead of case

I mentioned that blocks, fn definitions, and case were the three structures that needed to support this at the outset and then started to do my examples with the hardest of those (case). As I start implementing, I'll do the easier ones first.

though blocks sound simpler, python has no analog for them so I'll start with `fn`.

An `Fn` expression is defined in Glance like this:

```gleam
Fn(
    arguments: List(FnParameter),
    return_annotation: Option(Type),
    body: List(Statement),
  )
```

When transform_expression parses this, it will need to return three things:

* context where "next_function_id = xx + 1" --> I'm not actually sure this is necessary because it might only get incremented when you pass it forward. But if you have two statements in a single function that redefine a variable, it's probably better to make them unique.
* Statement with python.Function(name: "fn_def_xx", parameters (transformed arguments), body: List(python.statement)
* I *think* the expression is just `python.Variable("fn_def_xx")`. It's not a `Call` because `fn` is used to pass an anonymous function around as a first-class function; we're just changing it to be not anonymous.

## OK, I think I *finally* have a plan of attack:

1. ensure the `statement` function returns a list of multiple statements instead of just one (defaulting to a list with one element)
2. ensure the `statement` function constructs an expression context. This context will need to contain `next_function_id`
3. pass that context to `transform_expression` and to every single function that calls `transform_expression`
4. set up `transform_expression` to return context (next_function_id), statements, *and* expression, either as a tuple or record.
5. make sure statements returns the `statements` from that as well as the expression, in the proper order (statements first, then expression
6. make sure that whatever calls transform_statement handles a concat instead of a append.
7. hook up the `Fn` expression type to fill both those arrays.
8. write tests.
9. deal with blocks, then case statement.

(that went well)

Steps 1 through 8 complete.

## What about blocks?

Blocks are possibly weird. They're expressions, not statements. I feel like if I put a empty function before the statement that assigns to the block, there may be situations where all the locals I need are not available. But I can't come up with an example off the top of my head. The only ways I can think of to assign variables are using `let` (which is a statement) or by destructuring a case (which will be handled by the case examples I described earlier.

So for now I'll try implementing it the same as a def: insert a new function before the most recent statement encountered, and call that function wherever the expression was used as a block. The primary difference is we need a call instead of a variable at the place that the expression is replaced.