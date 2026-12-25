# DatastoreTableMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
datastoreTableMapped := shared.CreateDatastoreTableMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
datastoreTableMapped := shared.CreateDatastoreTableMappedStr(string{/* values here */})
```

### 

```go
datastoreTableMapped := shared.CreateDatastoreTableMappedNumber(float64{/* values here */})
```

### 

```go
datastoreTableMapped := shared.CreateDatastoreTableMappedBoolean(bool{/* values here */})
```

### 

```go
datastoreTableMapped := shared.CreateDatastoreTableMappedArrayOfDatastoreTable5([]shared.DatastoreTable5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreTableMapped.Type {
	case shared.DatastoreTableMappedTypeMapOfAny:
		// datastoreTableMapped.MapOfAny is populated
	case shared.DatastoreTableMappedTypeStr:
		// datastoreTableMapped.Str is populated
	case shared.DatastoreTableMappedTypeNumber:
		// datastoreTableMapped.Number is populated
	case shared.DatastoreTableMappedTypeBoolean:
		// datastoreTableMapped.Boolean is populated
	case shared.DatastoreTableMappedTypeArrayOfDatastoreTable5:
		// datastoreTableMapped.ArrayOfDatastoreTable5 is populated
}
```
