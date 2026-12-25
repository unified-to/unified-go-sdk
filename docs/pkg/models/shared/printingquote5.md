# PrintingQuote5


## Supported Types

### PrintingQuote1

```go
printingQuote5 := shared.CreatePrintingQuote5PrintingQuote1(shared.PrintingQuote1{/* values here */})
```

### 

```go
printingQuote5 := shared.CreatePrintingQuote5Str(string{/* values here */})
```

### 

```go
printingQuote5 := shared.CreatePrintingQuote5Number(float64{/* values here */})
```

### 

```go
printingQuote5 := shared.CreatePrintingQuote5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingQuote5.Type {
	case shared.PrintingQuote5TypePrintingQuote1:
		// printingQuote5.PrintingQuote1 is populated
	case shared.PrintingQuote5TypeStr:
		// printingQuote5.Str is populated
	case shared.PrintingQuote5TypeNumber:
		// printingQuote5.Number is populated
	case shared.PrintingQuote5TypeBoolean:
		// printingQuote5.Boolean is populated
}
```
