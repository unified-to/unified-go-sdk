# PlmPart5


## Supported Types

### PlmPart1

```go
plmPart5 := shared.CreatePlmPart5PlmPart1(shared.PlmPart1{/* values here */})
```

### 

```go
plmPart5 := shared.CreatePlmPart5Str(string{/* values here */})
```

### 

```go
plmPart5 := shared.CreatePlmPart5Number(float64{/* values here */})
```

### 

```go
plmPart5 := shared.CreatePlmPart5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmPart5.Type {
	case shared.PlmPart5TypePlmPart1:
		// plmPart5.PlmPart1 is populated
	case shared.PlmPart5TypeStr:
		// plmPart5.Str is populated
	case shared.PlmPart5TypeNumber:
		// plmPart5.Number is populated
	case shared.PlmPart5TypeBoolean:
		// plmPart5.Boolean is populated
}
```
