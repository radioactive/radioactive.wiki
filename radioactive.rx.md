radioactive.rx lets you expose an Rx.Observable as a radioactive expression and viceversa.
Docs are coming. In the meantime check out the [unit tests](https://github.com/radioactive/radioactive/blob/master/test/radioactive.rx.tests.coffee).

# To Rx.Observable

```typescript
radioactive.rx( expr: Function ) : Rx.Observable
```


# From Rx.Observable

```typescript
radioactive.rx( obs: Rx.Observable ) : Function
```

# From Rx.Observable ( roundtrip )

```typescript
radioactive.rx( obs: Rx.Observable, ( expr: Function ) => void ) : Rx.Observable
```


#  To Rx.Observable ( roundtrip )

```typescript
radioactive.rx( expr: Function, ( obs: Rx.Observable ) => void ) : Function
```

