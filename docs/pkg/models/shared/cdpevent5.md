# CdpEvent5


## Supported Types

### CdpEvent1

```go
cdpEvent5 := shared.CreateCdpEvent5CdpEvent1(shared.CdpEvent1{/* values here */})
```

### 

```go
cdpEvent5 := shared.CreateCdpEvent5Str(string{/* values here */})
```

### 

```go
cdpEvent5 := shared.CreateCdpEvent5Number(float64{/* values here */})
```

### 

```go
cdpEvent5 := shared.CreateCdpEvent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpEvent5.Type {
	case shared.CdpEvent5TypeCdpEvent1:
		// cdpEvent5.CdpEvent1 is populated
	case shared.CdpEvent5TypeStr:
		// cdpEvent5.Str is populated
	case shared.CdpEvent5TypeNumber:
		// cdpEvent5.Number is populated
	case shared.CdpEvent5TypeBoolean:
		// cdpEvent5.Boolean is populated
}
```
