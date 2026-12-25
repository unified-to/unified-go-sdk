# DatastoreDatabase5


## Supported Types

### DatastoreDatabase1

```go
datastoreDatabase5 := shared.CreateDatastoreDatabase5DatastoreDatabase1(shared.DatastoreDatabase1{/* values here */})
```

### 

```go
datastoreDatabase5 := shared.CreateDatastoreDatabase5Str(string{/* values here */})
```

### 

```go
datastoreDatabase5 := shared.CreateDatastoreDatabase5Number(float64{/* values here */})
```

### 

```go
datastoreDatabase5 := shared.CreateDatastoreDatabase5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch datastoreDatabase5.Type {
	case shared.DatastoreDatabase5TypeDatastoreDatabase1:
		// datastoreDatabase5.DatastoreDatabase1 is populated
	case shared.DatastoreDatabase5TypeStr:
		// datastoreDatabase5.Str is populated
	case shared.DatastoreDatabase5TypeNumber:
		// datastoreDatabase5.Number is populated
	case shared.DatastoreDatabase5TypeBoolean:
		// datastoreDatabase5.Boolean is populated
}
```
