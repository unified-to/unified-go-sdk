# UcFax5


## Supported Types

### UcFax1

```go
ucFax5 := shared.CreateUcFax5UcFax1(shared.UcFax1{/* values here */})
```

### 

```go
ucFax5 := shared.CreateUcFax5Str(string{/* values here */})
```

### 

```go
ucFax5 := shared.CreateUcFax5Number(float64{/* values here */})
```

### 

```go
ucFax5 := shared.CreateUcFax5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucFax5.Type {
	case shared.UcFax5TypeUcFax1:
		// ucFax5.UcFax1 is populated
	case shared.UcFax5TypeStr:
		// ucFax5.Str is populated
	case shared.UcFax5TypeNumber:
		// ucFax5.Number is populated
	case shared.UcFax5TypeBoolean:
		// ucFax5.Boolean is populated
}
```
