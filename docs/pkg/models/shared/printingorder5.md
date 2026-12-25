# PrintingOrder5


## Supported Types

### PrintingOrder1

```go
printingOrder5 := shared.CreatePrintingOrder5PrintingOrder1(shared.PrintingOrder1{/* values here */})
```

### 

```go
printingOrder5 := shared.CreatePrintingOrder5Str(string{/* values here */})
```

### 

```go
printingOrder5 := shared.CreatePrintingOrder5Number(float64{/* values here */})
```

### 

```go
printingOrder5 := shared.CreatePrintingOrder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingOrder5.Type {
	case shared.PrintingOrder5TypePrintingOrder1:
		// printingOrder5.PrintingOrder1 is populated
	case shared.PrintingOrder5TypeStr:
		// printingOrder5.Str is populated
	case shared.PrintingOrder5TypeNumber:
		// printingOrder5.Number is populated
	case shared.PrintingOrder5TypeBoolean:
		// printingOrder5.Boolean is populated
}
```
