# DatastoreTable5


## Supported Types

### DatastoreTable1

```go
datastoreTable5 := shared.CreateDatastoreTable5DatastoreTable1(shared.DatastoreTable1{/* values here */})
```

### 

```go
datastoreTable5 := shared.CreateDatastoreTable5Str(string{/* values here */})
```

### 

```go
datastoreTable5 := shared.CreateDatastoreTable5Number(float64{/* values here */})
```

### 

```go
datastoreTable5 := shared.CreateDatastoreTable5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreTable5.Type {
	case shared.DatastoreTable5TypeDatastoreTable1:
		// datastoreTable5.DatastoreTable1 is populated
	case shared.DatastoreTable5TypeStr:
		// datastoreTable5.Str is populated
	case shared.DatastoreTable5TypeNumber:
		// datastoreTable5.Number is populated
	case shared.DatastoreTable5TypeBoolean:
		// datastoreTable5.Boolean is populated
}
```
