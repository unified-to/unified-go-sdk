# HrisBankaccount5


## Supported Types

### HrisBankaccount1

```go
hrisBankaccount5 := shared.CreateHrisBankaccount5HrisBankaccount1(shared.HrisBankaccount1{/* values here */})
```

### 

```go
hrisBankaccount5 := shared.CreateHrisBankaccount5Str(string{/* values here */})
```

### 

```go
hrisBankaccount5 := shared.CreateHrisBankaccount5Number(float64{/* values here */})
```

### 

```go
hrisBankaccount5 := shared.CreateHrisBankaccount5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisBankaccount5.Type {
	case shared.HrisBankaccount5TypeHrisBankaccount1:
		// hrisBankaccount5.HrisBankaccount1 is populated
	case shared.HrisBankaccount5TypeStr:
		// hrisBankaccount5.Str is populated
	case shared.HrisBankaccount5TypeNumber:
		// hrisBankaccount5.Number is populated
	case shared.HrisBankaccount5TypeBoolean:
		// hrisBankaccount5.Boolean is populated
}
```
