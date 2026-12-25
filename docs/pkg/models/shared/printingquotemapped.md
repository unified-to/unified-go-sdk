# PrintingQuoteMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
printingQuoteMapped := shared.CreatePrintingQuoteMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
printingQuoteMapped := shared.CreatePrintingQuoteMappedStr(string{/* values here */})
```

### 

```go
printingQuoteMapped := shared.CreatePrintingQuoteMappedNumber(float64{/* values here */})
```

### 

```go
printingQuoteMapped := shared.CreatePrintingQuoteMappedBoolean(bool{/* values here */})
```

### 

```go
printingQuoteMapped := shared.CreatePrintingQuoteMappedArrayOfPrintingQuote5([]shared.PrintingQuote5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingQuoteMapped.Type {
	case shared.PrintingQuoteMappedTypeMapOfAny:
		// printingQuoteMapped.MapOfAny is populated
	case shared.PrintingQuoteMappedTypeStr:
		// printingQuoteMapped.Str is populated
	case shared.PrintingQuoteMappedTypeNumber:
		// printingQuoteMapped.Number is populated
	case shared.PrintingQuoteMappedTypeBoolean:
		// printingQuoteMapped.Boolean is populated
	case shared.PrintingQuoteMappedTypeArrayOfPrintingQuote5:
		// printingQuoteMapped.ArrayOfPrintingQuote5 is populated
}
```
