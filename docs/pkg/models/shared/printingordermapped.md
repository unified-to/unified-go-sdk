# PrintingOrderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
printingOrderMapped := shared.CreatePrintingOrderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
printingOrderMapped := shared.CreatePrintingOrderMappedStr(string{/* values here */})
```

### 

```go
printingOrderMapped := shared.CreatePrintingOrderMappedNumber(float64{/* values here */})
```

### 

```go
printingOrderMapped := shared.CreatePrintingOrderMappedBoolean(bool{/* values here */})
```

### 

```go
printingOrderMapped := shared.CreatePrintingOrderMappedArrayOfPrintingOrder5([]shared.PrintingOrder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingOrderMapped.Type {
	case shared.PrintingOrderMappedTypeMapOfAny:
		// printingOrderMapped.MapOfAny is populated
	case shared.PrintingOrderMappedTypeStr:
		// printingOrderMapped.Str is populated
	case shared.PrintingOrderMappedTypeNumber:
		// printingOrderMapped.Number is populated
	case shared.PrintingOrderMappedTypeBoolean:
		// printingOrderMapped.Boolean is populated
	case shared.PrintingOrderMappedTypeArrayOfPrintingOrder5:
		// printingOrderMapped.ArrayOfPrintingOrder5 is populated
}
```
