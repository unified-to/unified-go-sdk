# PrintingProductMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
printingProductMapped := shared.CreatePrintingProductMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
printingProductMapped := shared.CreatePrintingProductMappedStr(string{/* values here */})
```

### 

```go
printingProductMapped := shared.CreatePrintingProductMappedNumber(float64{/* values here */})
```

### 

```go
printingProductMapped := shared.CreatePrintingProductMappedBoolean(bool{/* values here */})
```

### 

```go
printingProductMapped := shared.CreatePrintingProductMappedArrayOfPrintingProduct5([]shared.PrintingProduct5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingProductMapped.Type {
	case shared.PrintingProductMappedTypeMapOfAny:
		// printingProductMapped.MapOfAny is populated
	case shared.PrintingProductMappedTypeStr:
		// printingProductMapped.Str is populated
	case shared.PrintingProductMappedTypeNumber:
		// printingProductMapped.Number is populated
	case shared.PrintingProductMappedTypeBoolean:
		// printingProductMapped.Boolean is populated
	case shared.PrintingProductMappedTypeArrayOfPrintingProduct5:
		// printingProductMapped.ArrayOfPrintingProduct5 is populated
}
```
