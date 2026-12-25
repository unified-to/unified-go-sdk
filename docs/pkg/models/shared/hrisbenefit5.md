# HrisBenefit5


## Supported Types

### HrisBenefit1

```go
hrisBenefit5 := shared.CreateHrisBenefit5HrisBenefit1(shared.HrisBenefit1{/* values here */})
```

### 

```go
hrisBenefit5 := shared.CreateHrisBenefit5Str(string{/* values here */})
```

### 

```go
hrisBenefit5 := shared.CreateHrisBenefit5Number(float64{/* values here */})
```

### 

```go
hrisBenefit5 := shared.CreateHrisBenefit5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisBenefit5.Type {
	case shared.HrisBenefit5TypeHrisBenefit1:
		// hrisBenefit5.HrisBenefit1 is populated
	case shared.HrisBenefit5TypeStr:
		// hrisBenefit5.Str is populated
	case shared.HrisBenefit5TypeNumber:
		// hrisBenefit5.Number is populated
	case shared.HrisBenefit5TypeBoolean:
		// hrisBenefit5.Boolean is populated
}
```
