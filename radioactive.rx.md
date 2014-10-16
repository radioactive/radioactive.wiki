radioactive.rx lets you expose an Rx.Observable as a radioactive expression and viceversa.
Docs are coming. In the meantime check out the [unit tests](https://github.com/radioactive/radioactive/blob/master/test/radioactive.rx.tests.coffee).

# Expr to Rx.Observable

`radioactive.rx( expr: Function ) : Rx.Observable`


# Rx.Observable to Expr

`radioactive.rx( obs: Rx.Observable ) : Function`


# Rx.Observable to Expr and Back

`radioactive.rx( obs: Rx.Observable, ( expr: Function ) => void ) : Rx.Observable`


#  Expr to Rx.Observable and Back

`radioactive.rx( expr: Function, ( obs: Rx.Observable ) => void ) : Function`