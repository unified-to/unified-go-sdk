# AtsJobMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsJobMapped := shared.CreateAtsJobMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsJobMapped := shared.CreateAtsJobMappedStr(string{/* values here */})
```

### 

```go
atsJobMapped := shared.CreateAtsJobMappedNumber(float64{/* values here */})
```

### 

```go
atsJobMapped := shared.CreateAtsJobMappedBoolean(bool{/* values here */})
```

### 

```go
atsJobMapped := shared.CreateAtsJobMappedArrayOfAtsJob5([]shared.AtsJob5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsJobMapped.Type {
	case shared.AtsJobMappedTypeMapOfAny:
		// atsJobMapped.MapOfAny is populated
	case shared.AtsJobMappedTypeStr:
		// atsJobMapped.Str is populated
	case shared.AtsJobMappedTypeNumber:
		// atsJobMapped.Number is populated
	case shared.AtsJobMappedTypeBoolean:
		// atsJobMapped.Boolean is populated
	case shared.AtsJobMappedTypeArrayOfAtsJob5:
		// atsJobMapped.ArrayOfAtsJob5 is populated
}
```
