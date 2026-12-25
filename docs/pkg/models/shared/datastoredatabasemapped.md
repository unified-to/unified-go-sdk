# DatastoreDatabaseMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
datastoreDatabaseMapped := shared.CreateDatastoreDatabaseMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
datastoreDatabaseMapped := shared.CreateDatastoreDatabaseMappedStr(string{/* values here */})
```

### 

```go
datastoreDatabaseMapped := shared.CreateDatastoreDatabaseMappedNumber(float64{/* values here */})
```

### 

```go
datastoreDatabaseMapped := shared.CreateDatastoreDatabaseMappedBoolean(bool{/* values here */})
```

### 

```go
datastoreDatabaseMapped := shared.CreateDatastoreDatabaseMappedArrayOfDatastoreDatabase5([]shared.DatastoreDatabase5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreDatabaseMapped.Type {
	case shared.DatastoreDatabaseMappedTypeMapOfAny:
		// datastoreDatabaseMapped.MapOfAny is populated
	case shared.DatastoreDatabaseMappedTypeStr:
		// datastoreDatabaseMapped.Str is populated
	case shared.DatastoreDatabaseMappedTypeNumber:
		// datastoreDatabaseMapped.Number is populated
	case shared.DatastoreDatabaseMappedTypeBoolean:
		// datastoreDatabaseMapped.Boolean is populated
	case shared.DatastoreDatabaseMappedTypeArrayOfDatastoreDatabase5:
		// datastoreDatabaseMapped.ArrayOfDatastoreDatabase5 is populated
}
```
