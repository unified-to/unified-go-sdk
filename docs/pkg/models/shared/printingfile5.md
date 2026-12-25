# PrintingFile5


## Supported Types

### PrintingFile1

```go
printingFile5 := shared.CreatePrintingFile5PrintingFile1(shared.PrintingFile1{/* values here */})
```

### 

```go
printingFile5 := shared.CreatePrintingFile5Str(string{/* values here */})
```

### 

```go
printingFile5 := shared.CreatePrintingFile5Number(float64{/* values here */})
```

### 

```go
printingFile5 := shared.CreatePrintingFile5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingFile5.Type {
	case shared.PrintingFile5TypePrintingFile1:
		// printingFile5.PrintingFile1 is populated
	case shared.PrintingFile5TypeStr:
		// printingFile5.Str is populated
	case shared.PrintingFile5TypeNumber:
		// printingFile5.Number is populated
	case shared.PrintingFile5TypeBoolean:
		// printingFile5.Boolean is populated
}
```
