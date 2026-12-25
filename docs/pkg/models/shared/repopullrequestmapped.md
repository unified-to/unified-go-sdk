# RepoPullrequestMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
repoPullrequestMapped := shared.CreateRepoPullrequestMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
repoPullrequestMapped := shared.CreateRepoPullrequestMappedStr(string{/* values here */})
```

### 

```go
repoPullrequestMapped := shared.CreateRepoPullrequestMappedNumber(float64{/* values here */})
```

### 

```go
repoPullrequestMapped := shared.CreateRepoPullrequestMappedBoolean(bool{/* values here */})
```

### 

```go
repoPullrequestMapped := shared.CreateRepoPullrequestMappedArrayOfRepoPullrequest5([]shared.RepoPullrequest5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoPullrequestMapped.Type {
	case shared.RepoPullrequestMappedTypeMapOfAny:
		// repoPullrequestMapped.MapOfAny is populated
	case shared.RepoPullrequestMappedTypeStr:
		// repoPullrequestMapped.Str is populated
	case shared.RepoPullrequestMappedTypeNumber:
		// repoPullrequestMapped.Number is populated
	case shared.RepoPullrequestMappedTypeBoolean:
		// repoPullrequestMapped.Boolean is populated
	case shared.RepoPullrequestMappedTypeArrayOfRepoPullrequest5:
		// repoPullrequestMapped.ArrayOfRepoPullrequest5 is populated
}
```
