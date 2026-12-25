# CrmPipelineMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
crmPipelineMapped := shared.CreateCrmPipelineMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
crmPipelineMapped := shared.CreateCrmPipelineMappedStr(string{/* values here */})
```

### 

```go
crmPipelineMapped := shared.CreateCrmPipelineMappedNumber(float64{/* values here */})
```

### 

```go
crmPipelineMapped := shared.CreateCrmPipelineMappedBoolean(bool{/* values here */})
```

### 

```go
crmPipelineMapped := shared.CreateCrmPipelineMappedArrayOfCrmPipeline5([]shared.CrmPipeline5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmPipelineMapped.Type {
	case shared.CrmPipelineMappedTypeMapOfAny:
		// crmPipelineMapped.MapOfAny is populated
	case shared.CrmPipelineMappedTypeStr:
		// crmPipelineMapped.Str is populated
	case shared.CrmPipelineMappedTypeNumber:
		// crmPipelineMapped.Number is populated
	case shared.CrmPipelineMappedTypeBoolean:
		// crmPipelineMapped.Boolean is populated
	case shared.CrmPipelineMappedTypeArrayOfCrmPipeline5:
		// crmPipelineMapped.ArrayOfCrmPipeline5 is populated
}
```
