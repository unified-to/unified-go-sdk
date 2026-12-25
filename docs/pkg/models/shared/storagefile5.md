# StorageFile5


## Supported Types

### StorageFile1

```go
storageFile5 := shared.CreateStorageFile5StorageFile1(shared.StorageFile1{/* values here */})
```

### 

```go
storageFile5 := shared.CreateStorageFile5Str(string{/* values here */})
```

### 

```go
storageFile5 := shared.CreateStorageFile5Number(float64{/* values here */})
```

### 

```go
storageFile5 := shared.CreateStorageFile5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch storageFile5.Type {
	case shared.StorageFile5TypeStorageFile1:
		// storageFile5.StorageFile1 is populated
	case shared.StorageFile5TypeStr:
		// storageFile5.Str is populated
	case shared.StorageFile5TypeNumber:
		// storageFile5.Number is populated
	case shared.StorageFile5TypeBoolean:
		// storageFile5.Boolean is populated
}
```
