# KmsSpace5


## Supported Types

### KmsSpace1

```go
kmsSpace5 := shared.CreateKmsSpace5KmsSpace1(shared.KmsSpace1{/* values here */})
```

### 

```go
kmsSpace5 := shared.CreateKmsSpace5Str(string{/* values here */})
```

### 

```go
kmsSpace5 := shared.CreateKmsSpace5Number(float64{/* values here */})
```

### 

```go
kmsSpace5 := shared.CreateKmsSpace5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch kmsSpace5.Type {
	case shared.KmsSpace5TypeKmsSpace1:
		// kmsSpace5.KmsSpace1 is populated
	case shared.KmsSpace5TypeStr:
		// kmsSpace5.Str is populated
	case shared.KmsSpace5TypeNumber:
		// kmsSpace5.Number is populated
	case shared.KmsSpace5TypeBoolean:
		// kmsSpace5.Boolean is populated
}
```
