# CdpSource5


## Supported Types

### CdpSource1

```go
cdpSource5 := shared.CreateCdpSource5CdpSource1(shared.CdpSource1{/* values here */})
```

### 

```go
cdpSource5 := shared.CreateCdpSource5Str(string{/* values here */})
```

### 

```go
cdpSource5 := shared.CreateCdpSource5Number(float64{/* values here */})
```

### 

```go
cdpSource5 := shared.CreateCdpSource5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpSource5.Type {
	case shared.CdpSource5TypeCdpSource1:
		// cdpSource5.CdpSource1 is populated
	case shared.CdpSource5TypeStr:
		// cdpSource5.Str is populated
	case shared.CdpSource5TypeNumber:
		// cdpSource5.Number is populated
	case shared.CdpSource5TypeBoolean:
		// cdpSource5.Boolean is populated
}
```
