# PrintingFileMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
printingFileMapped := shared.CreatePrintingFileMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
printingFileMapped := shared.CreatePrintingFileMappedStr(string{/* values here */})
```

### 

```go
printingFileMapped := shared.CreatePrintingFileMappedNumber(float64{/* values here */})
```

### 

```go
printingFileMapped := shared.CreatePrintingFileMappedBoolean(bool{/* values here */})
```

### 

```go
printingFileMapped := shared.CreatePrintingFileMappedArrayOfPrintingFile5([]shared.PrintingFile5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch printingFileMapped.Type {
	case shared.PrintingFileMappedTypeMapOfAny:
		// printingFileMapped.MapOfAny is populated
	case shared.PrintingFileMappedTypeStr:
		// printingFileMapped.Str is populated
	case shared.PrintingFileMappedTypeNumber:
		// printingFileMapped.Number is populated
	case shared.PrintingFileMappedTypeBoolean:
		// printingFileMapped.Boolean is populated
	case shared.PrintingFileMappedTypeArrayOfPrintingFile5:
		// printingFileMapped.ArrayOfPrintingFile5 is populated
}
```
