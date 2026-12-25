# PrintingTemplate5


## Supported Types

### PrintingTemplate1

```go
printingTemplate5 := shared.CreatePrintingTemplate5PrintingTemplate1(shared.PrintingTemplate1{/* values here */})
```

### 

```go
printingTemplate5 := shared.CreatePrintingTemplate5Str(string{/* values here */})
```

### 

```go
printingTemplate5 := shared.CreatePrintingTemplate5Number(float64{/* values here */})
```

### 

```go
printingTemplate5 := shared.CreatePrintingTemplate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingTemplate5.Type {
	case shared.PrintingTemplate5TypePrintingTemplate1:
		// printingTemplate5.PrintingTemplate1 is populated
	case shared.PrintingTemplate5TypeStr:
		// printingTemplate5.Str is populated
	case shared.PrintingTemplate5TypeNumber:
		// printingTemplate5.Number is populated
	case shared.PrintingTemplate5TypeBoolean:
		// printingTemplate5.Boolean is populated
}
```
