# QmsIssueMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
qmsIssueMapped := shared.CreateQmsIssueMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
qmsIssueMapped := shared.CreateQmsIssueMappedStr(string{/* values here */})
```

### 

```go
qmsIssueMapped := shared.CreateQmsIssueMappedNumber(float64{/* values here */})
```

### 

```go
qmsIssueMapped := shared.CreateQmsIssueMappedBoolean(bool{/* values here */})
```

### 

```go
qmsIssueMapped := shared.CreateQmsIssueMappedArrayOfQmsIssue5([]shared.QmsIssue5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsIssueMapped.Type {
	case shared.QmsIssueMappedTypeMapOfAny:
		// qmsIssueMapped.MapOfAny is populated
	case shared.QmsIssueMappedTypeStr:
		// qmsIssueMapped.Str is populated
	case shared.QmsIssueMappedTypeNumber:
		// qmsIssueMapped.Number is populated
	case shared.QmsIssueMappedTypeBoolean:
		// qmsIssueMapped.Boolean is populated
	case shared.QmsIssueMappedTypeArrayOfQmsIssue5:
		// qmsIssueMapped.ArrayOfQmsIssue5 is populated
}
```
