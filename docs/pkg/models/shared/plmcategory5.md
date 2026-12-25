# PlmCategory5


## Supported Types

### PlmCategory1

```go
plmCategory5 := shared.CreatePlmCategory5PlmCategory1(shared.PlmCategory1{/* values here */})
```

### 

```go
plmCategory5 := shared.CreatePlmCategory5Str(string{/* values here */})
```

### 

```go
plmCategory5 := shared.CreatePlmCategory5Number(float64{/* values here */})
```

### 

```go
plmCategory5 := shared.CreatePlmCategory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmCategory5.Type {
	case shared.PlmCategory5TypePlmCategory1:
		// plmCategory5.PlmCategory1 is populated
	case shared.PlmCategory5TypeStr:
		// plmCategory5.Str is populated
	case shared.PlmCategory5TypeNumber:
		// plmCategory5.Number is populated
	case shared.PlmCategory5TypeBoolean:
		// plmCategory5.Boolean is populated
}
```
