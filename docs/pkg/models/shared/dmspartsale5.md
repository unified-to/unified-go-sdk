# DmsPartsale5


## Supported Types

### DmsPartsale1

```go
dmsPartsale5 := shared.CreateDmsPartsale5DmsPartsale1(shared.DmsPartsale1{/* values here */})
```

### 

```go
dmsPartsale5 := shared.CreateDmsPartsale5Str(string{/* values here */})
```

### 

```go
dmsPartsale5 := shared.CreateDmsPartsale5Number(float64{/* values here */})
```

### 

```go
dmsPartsale5 := shared.CreateDmsPartsale5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsPartsale5.Type {
	case shared.DmsPartsale5TypeDmsPartsale1:
		// dmsPartsale5.DmsPartsale1 is populated
	case shared.DmsPartsale5TypeStr:
		// dmsPartsale5.Str is populated
	case shared.DmsPartsale5TypeNumber:
		// dmsPartsale5.Number is populated
	case shared.DmsPartsale5TypeBoolean:
		// dmsPartsale5.Boolean is populated
}
```
