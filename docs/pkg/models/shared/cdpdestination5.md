# CdpDestination5


## Supported Types

### CdpDestination1

```go
cdpDestination5 := shared.CreateCdpDestination5CdpDestination1(shared.CdpDestination1{/* values here */})
```

### 

```go
cdpDestination5 := shared.CreateCdpDestination5Str(string{/* values here */})
```

### 

```go
cdpDestination5 := shared.CreateCdpDestination5Number(float64{/* values here */})
```

### 

```go
cdpDestination5 := shared.CreateCdpDestination5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpDestination5.Type {
	case shared.CdpDestination5TypeCdpDestination1:
		// cdpDestination5.CdpDestination1 is populated
	case shared.CdpDestination5TypeStr:
		// cdpDestination5.Str is populated
	case shared.CdpDestination5TypeNumber:
		// cdpDestination5.Number is populated
	case shared.CdpDestination5TypeBoolean:
		// cdpDestination5.Boolean is populated
}
```
