### Pointer in go 

_________ -> error

var x *int

*x = 20 


_________ -> worked

px := new(int)

*px = 30

x = px
