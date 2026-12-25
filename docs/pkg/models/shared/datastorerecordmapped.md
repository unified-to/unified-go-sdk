# DatastoreRecordMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
datastoreRecordMapped := shared.CreateDatastoreRecordMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
datastoreRecordMapped := shared.CreateDatastoreRecordMappedStr(string{/* values here */})
```

### 

```go
datastoreRecordMapped := shared.CreateDatastoreRecordMappedNumber(float64{/* values here */})
```

### 

```go
datastoreRecordMapped := shared.CreateDatastoreRecordMappedBoolean(bool{/* values here */})
```

### 

```go
datastoreRecordMapped := shared.CreateDatastoreRecordMappedArrayOfDatastoreRecord5([]shared.DatastoreRecord5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreRecordMapped.Type {
	case shared.DatastoreRecordMappedTypeMapOfAny:
		// datastoreRecordMapped.MapOfAny is populated
	case shared.DatastoreRecordMappedTypeStr:
		// datastoreRecordMapped.Str is populated
	case shared.DatastoreRecordMappedTypeNumber:
		// datastoreRecordMapped.Number is populated
	case shared.DatastoreRecordMappedTypeBoolean:
		// datastoreRecordMapped.Boolean is populated
	case shared.DatastoreRecordMappedTypeArrayOfDatastoreRecord5:
		// datastoreRecordMapped.ArrayOfDatastoreRecord5 is populated
}
```
