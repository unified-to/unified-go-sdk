# PrintingTemplateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
printingTemplateMapped := shared.CreatePrintingTemplateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
printingTemplateMapped := shared.CreatePrintingTemplateMappedStr(string{/* values here */})
```

### 

```go
printingTemplateMapped := shared.CreatePrintingTemplateMappedNumber(float64{/* values here */})
```

### 

```go
printingTemplateMapped := shared.CreatePrintingTemplateMappedBoolean(bool{/* values here */})
```

### 

```go
printingTemplateMapped := shared.CreatePrintingTemplateMappedArrayOfPrintingTemplate5([]shared.PrintingTemplate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingTemplateMapped.Type {
	case shared.PrintingTemplateMappedTypeMapOfAny:
		// printingTemplateMapped.MapOfAny is populated
	case shared.PrintingTemplateMappedTypeStr:
		// printingTemplateMapped.Str is populated
	case shared.PrintingTemplateMappedTypeNumber:
		// printingTemplateMapped.Number is populated
	case shared.PrintingTemplateMappedTypeBoolean:
		// printingTemplateMapped.Boolean is populated
	case shared.PrintingTemplateMappedTypeArrayOfPrintingTemplate5:
		// printingTemplateMapped.ArrayOfPrintingTemplate5 is populated
}
```
