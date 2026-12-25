# AccountingSalesreceipt5


## Supported Types

### AccountingSalesreceipt1

```go
accountingSalesreceipt5 := shared.CreateAccountingSalesreceipt5AccountingSalesreceipt1(shared.AccountingSalesreceipt1{/* values here */})
```

### 

```go
accountingSalesreceipt5 := shared.CreateAccountingSalesreceipt5Str(string{/* values here */})
```

### 

```go
accountingSalesreceipt5 := shared.CreateAccountingSalesreceipt5Number(float64{/* values here */})
```

### 

```go
accountingSalesreceipt5 := shared.CreateAccountingSalesreceipt5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingSalesreceipt5.Type {
	case shared.AccountingSalesreceipt5TypeAccountingSalesreceipt1:
		// accountingSalesreceipt5.AccountingSalesreceipt1 is populated
	case shared.AccountingSalesreceipt5TypeStr:
		// accountingSalesreceipt5.Str is populated
	case shared.AccountingSalesreceipt5TypeNumber:
		// accountingSalesreceipt5.Number is populated
	case shared.AccountingSalesreceipt5TypeBoolean:
		// accountingSalesreceipt5.Boolean is populated
}
```
