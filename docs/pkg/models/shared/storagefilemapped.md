# StorageFileMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
storageFileMapped := shared.CreateStorageFileMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
storageFileMapped := shared.CreateStorageFileMappedStr(string{/* values here */})
```

### 

```go
storageFileMapped := shared.CreateStorageFileMappedNumber(float64{/* values here */})
```

### 

```go
storageFileMapped := shared.CreateStorageFileMappedBoolean(bool{/* values here */})
```

### 

```go
storageFileMapped := shared.CreateStorageFileMappedArrayOfStorageFile5([]shared.StorageFile5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch storageFileMapped.Type {
	case shared.StorageFileMappedTypeMapOfAny:
		// storageFileMapped.MapOfAny is populated
	case shared.StorageFileMappedTypeStr:
		// storageFileMapped.Str is populated
	case shared.StorageFileMappedTypeNumber:
		// storageFileMapped.Number is populated
	case shared.StorageFileMappedTypeBoolean:
		// storageFileMapped.Boolean is populated
	case shared.StorageFileMappedTypeArrayOfStorageFile5:
		// storageFileMapped.ArrayOfStorageFile5 is populated
}
```
