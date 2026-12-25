# HrisTaxwithholding5


## Supported Types

### HrisTaxwithholding1

```go
hrisTaxwithholding5 := shared.CreateHrisTaxwithholding5HrisTaxwithholding1(shared.HrisTaxwithholding1{/* values here */})
```

### 

```go
hrisTaxwithholding5 := shared.CreateHrisTaxwithholding5Str(string{/* values here */})
```

### 

```go
hrisTaxwithholding5 := shared.CreateHrisTaxwithholding5Number(float64{/* values here */})
```

### 

```go
hrisTaxwithholding5 := shared.CreateHrisTaxwithholding5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTaxwithholding5.Type {
	case shared.HrisTaxwithholding5TypeHrisTaxwithholding1:
		// hrisTaxwithholding5.HrisTaxwithholding1 is populated
	case shared.HrisTaxwithholding5TypeStr:
		// hrisTaxwithholding5.Str is populated
	case shared.HrisTaxwithholding5TypeNumber:
		// hrisTaxwithholding5.Number is populated
	case shared.HrisTaxwithholding5TypeBoolean:
		// hrisTaxwithholding5.Boolean is populated
}
```
