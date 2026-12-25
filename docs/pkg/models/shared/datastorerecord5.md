# DatastoreRecord5


## Supported Types

### DatastoreRecord1

```go
datastoreRecord5 := shared.CreateDatastoreRecord5DatastoreRecord1(shared.DatastoreRecord1{/* values here */})
```

### 

```go
datastoreRecord5 := shared.CreateDatastoreRecord5Str(string{/* values here */})
```

### 

```go
datastoreRecord5 := shared.CreateDatastoreRecord5Number(float64{/* values here */})
```

### 

```go
datastoreRecord5 := shared.CreateDatastoreRecord5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreRecord5.Type {
	case shared.DatastoreRecord5TypeDatastoreRecord1:
		// datastoreRecord5.DatastoreRecord1 is populated
	case shared.DatastoreRecord5TypeStr:
		// datastoreRecord5.Str is populated
	case shared.DatastoreRecord5TypeNumber:
		// datastoreRecord5.Number is populated
	case shared.DatastoreRecord5TypeBoolean:
		// datastoreRecord5.Boolean is populated
}
```
