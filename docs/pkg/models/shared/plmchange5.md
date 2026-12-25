# PlmChange5


## Supported Types

### PlmChange1

```go
plmChange5 := shared.CreatePlmChange5PlmChange1(shared.PlmChange1{/* values here */})
```

### 

```go
plmChange5 := shared.CreatePlmChange5Str(string{/* values here */})
```

### 

```go
plmChange5 := shared.CreatePlmChange5Number(float64{/* values here */})
```

### 

```go
plmChange5 := shared.CreatePlmChange5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmChange5.Type {
	case shared.PlmChange5TypePlmChange1:
		// plmChange5.PlmChange1 is populated
	case shared.PlmChange5TypeStr:
		// plmChange5.Str is populated
	case shared.PlmChange5TypeNumber:
		// plmChange5.Number is populated
	case shared.PlmChange5TypeBoolean:
		// plmChange5.Boolean is populated
}
```
