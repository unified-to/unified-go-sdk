# KmsPage5


## Supported Types

### KmsPage1

```go
kmsPage5 := shared.CreateKmsPage5KmsPage1(shared.KmsPage1{/* values here */})
```

### 

```go
kmsPage5 := shared.CreateKmsPage5Str(string{/* values here */})
```

### 

```go
kmsPage5 := shared.CreateKmsPage5Number(float64{/* values here */})
```

### 

```go
kmsPage5 := shared.CreateKmsPage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch kmsPage5.Type {
	case shared.KmsPage5TypeKmsPage1:
		// kmsPage5.KmsPage1 is populated
	case shared.KmsPage5TypeStr:
		// kmsPage5.Str is populated
	case shared.KmsPage5TypeNumber:
		// kmsPage5.Number is populated
	case shared.KmsPage5TypeBoolean:
		// kmsPage5.Boolean is populated
}
```
