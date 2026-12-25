# PrintingProduct5


## Supported Types

### PrintingProduct1

```go
printingProduct5 := shared.CreatePrintingProduct5PrintingProduct1(shared.PrintingProduct1{/* values here */})
```

### 

```go
printingProduct5 := shared.CreatePrintingProduct5Str(string{/* values here */})
```

### 

```go
printingProduct5 := shared.CreatePrintingProduct5Number(float64{/* values here */})
```

### 

```go
printingProduct5 := shared.CreatePrintingProduct5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingProduct5.Type {
	case shared.PrintingProduct5TypePrintingProduct1:
		// printingProduct5.PrintingProduct1 is populated
	case shared.PrintingProduct5TypeStr:
		// printingProduct5.Str is populated
	case shared.PrintingProduct5TypeNumber:
		// printingProduct5.Number is populated
	case shared.PrintingProduct5TypeBoolean:
		// printingProduct5.Boolean is populated
}
```
