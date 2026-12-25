# PlmBomline5


## Supported Types

### PlmBomline1

```go
plmBomline5 := shared.CreatePlmBomline5PlmBomline1(shared.PlmBomline1{/* values here */})
```

### 

```go
plmBomline5 := shared.CreatePlmBomline5Str(string{/* values here */})
```

### 

```go
plmBomline5 := shared.CreatePlmBomline5Number(float64{/* values here */})
```

### 

```go
plmBomline5 := shared.CreatePlmBomline5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmBomline5.Type {
	case shared.PlmBomline5TypePlmBomline1:
		// plmBomline5.PlmBomline1 is populated
	case shared.PlmBomline5TypeStr:
		// plmBomline5.Str is populated
	case shared.PlmBomline5TypeNumber:
		// plmBomline5.Number is populated
	case shared.PlmBomline5TypeBoolean:
		// plmBomline5.Boolean is populated
}
```
