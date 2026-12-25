# DatastoreQueryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
datastoreQueryMapped := shared.CreateDatastoreQueryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
datastoreQueryMapped := shared.CreateDatastoreQueryMappedStr(string{/* values here */})
```

### 

```go
datastoreQueryMapped := shared.CreateDatastoreQueryMappedNumber(float64{/* values here */})
```

### 

```go
datastoreQueryMapped := shared.CreateDatastoreQueryMappedBoolean(bool{/* values here */})
```

### 

```go
datastoreQueryMapped := shared.CreateDatastoreQueryMappedArrayOfDatastoreQuery5([]shared.DatastoreQuery5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreQueryMapped.Type {
	case shared.DatastoreQueryMappedTypeMapOfAny:
		// datastoreQueryMapped.MapOfAny is populated
	case shared.DatastoreQueryMappedTypeStr:
		// datastoreQueryMapped.Str is populated
	case shared.DatastoreQueryMappedTypeNumber:
		// datastoreQueryMapped.Number is populated
	case shared.DatastoreQueryMappedTypeBoolean:
		// datastoreQueryMapped.Boolean is populated
	case shared.DatastoreQueryMappedTypeArrayOfDatastoreQuery5:
		// datastoreQueryMapped.ArrayOfDatastoreQuery5 is populated
}
```
