# DatastoreQuery5


## Supported Types

### DatastoreQuery1

```go
datastoreQuery5 := shared.CreateDatastoreQuery5DatastoreQuery1(shared.DatastoreQuery1{/* values here */})
```

### 

```go
datastoreQuery5 := shared.CreateDatastoreQuery5Str(string{/* values here */})
```

### 

```go
datastoreQuery5 := shared.CreateDatastoreQuery5Number(float64{/* values here */})
```

### 

```go
datastoreQuery5 := shared.CreateDatastoreQuery5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreQuery5.Type {
	case shared.DatastoreQuery5TypeDatastoreQuery1:
		// datastoreQuery5.DatastoreQuery1 is populated
	case shared.DatastoreQuery5TypeStr:
		// datastoreQuery5.Str is populated
	case shared.DatastoreQuery5TypeNumber:
		// datastoreQuery5.Number is populated
	case shared.DatastoreQuery5TypeBoolean:
		// datastoreQuery5.Boolean is populated
}
```
