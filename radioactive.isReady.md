A common use case is to test on whether a radioactive expression is ready or pending. Note: This can only be used within an expression.

```coffee-script
radioactive ->
  if radioactive.isReady -> getName()
    getName()
  else
    "..."
```

For the case above you may want to use [[radioactive.ifReady()]] instead.
If pending can run both inside and outside an expression.

```coffee-script

radioactive.ifReady getName, "..."

```