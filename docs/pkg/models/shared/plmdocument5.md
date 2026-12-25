# PlmDocument5


## Supported Types

### PlmDocument1

```go
plmDocument5 := shared.CreatePlmDocument5PlmDocument1(shared.PlmDocument1{/* values here */})
```

### 

```go
plmDocument5 := shared.CreatePlmDocument5Str(string{/* values here */})
```

### 

```go
plmDocument5 := shared.CreatePlmDocument5Number(float64{/* values here */})
```

### 

```go
plmDocument5 := shared.CreatePlmDocument5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmDocument5.Type {
	case shared.PlmDocument5TypePlmDocument1:
		// plmDocument5.PlmDocument1 is populated
	case shared.PlmDocument5TypeStr:
		// plmDocument5.Str is populated
	case shared.PlmDocument5TypeNumber:
		// plmDocument5.Number is populated
	case shared.PlmDocument5TypeBoolean:
		// plmDocument5.Boolean is populated
}
```
