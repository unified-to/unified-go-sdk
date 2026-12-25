# QmsAuditMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
qmsAuditMapped := shared.CreateQmsAuditMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
qmsAuditMapped := shared.CreateQmsAuditMappedStr(string{/* values here */})
```

### 

```go
qmsAuditMapped := shared.CreateQmsAuditMappedNumber(float64{/* values here */})
```

### 

```go
qmsAuditMapped := shared.CreateQmsAuditMappedBoolean(bool{/* values here */})
```

### 

```go
qmsAuditMapped := shared.CreateQmsAuditMappedArrayOfQmsAudit5([]shared.QmsAudit5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsAuditMapped.Type {
	case shared.QmsAuditMappedTypeMapOfAny:
		// qmsAuditMapped.MapOfAny is populated
	case shared.QmsAuditMappedTypeStr:
		// qmsAuditMapped.Str is populated
	case shared.QmsAuditMappedTypeNumber:
		// qmsAuditMapped.Number is populated
	case shared.QmsAuditMappedTypeBoolean:
		// qmsAuditMapped.Boolean is populated
	case shared.QmsAuditMappedTypeArrayOfQmsAudit5:
		// qmsAuditMapped.ArrayOfQmsAudit5 is populated
}
```
