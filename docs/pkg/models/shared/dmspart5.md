# DmsPart5


## Supported Types

### DmsPart1

```go
dmsPart5 := shared.CreateDmsPart5DmsPart1(shared.DmsPart1{/* values here */})
```

### 

```go
dmsPart5 := shared.CreateDmsPart5Str(string{/* values here */})
```

### 

```go
dmsPart5 := shared.CreateDmsPart5Number(float64{/* values here */})
```

### 

```go
dmsPart5 := shared.CreateDmsPart5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsPart5.Type {
	case shared.DmsPart5TypeDmsPart1:
		// dmsPart5.DmsPart1 is populated
	case shared.DmsPart5TypeStr:
		// dmsPart5.Str is populated
	case shared.DmsPart5TypeNumber:
		// dmsPart5.Number is populated
	case shared.DmsPart5TypeBoolean:
		// dmsPart5.Boolean is populated
}
```
