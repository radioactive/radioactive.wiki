A common use case is to test on whether a radioactive expression is ready or pending. Note: This can only be used within an expression.

```coffee-script
radioactive ->
  if radioactive.isPending -> getName()
    "..."
  else
    getName()
```