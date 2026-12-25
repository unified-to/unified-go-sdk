# KmsComment5


## Supported Types

### KmsComment1

```go
kmsComment5 := shared.CreateKmsComment5KmsComment1(shared.KmsComment1{/* values here */})
```

### 

```go
kmsComment5 := shared.CreateKmsComment5Str(string{/* values here */})
```

### 

```go
kmsComment5 := shared.CreateKmsComment5Number(float64{/* values here */})
```

### 

```go
kmsComment5 := shared.CreateKmsComment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch kmsComment5.Type {
	case shared.KmsComment5TypeKmsComment1:
		// kmsComment5.KmsComment1 is populated
	case shared.KmsComment5TypeStr:
		// kmsComment5.Str is populated
	case shared.KmsComment5TypeNumber:
		// kmsComment5.Number is populated
	case shared.KmsComment5TypeBoolean:
		// kmsComment5.Boolean is populated
}
```
