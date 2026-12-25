# CdpActivation5


## Supported Types

### CdpActivation1

```go
cdpActivation5 := shared.CreateCdpActivation5CdpActivation1(shared.CdpActivation1{/* values here */})
```

### 

```go
cdpActivation5 := shared.CreateCdpActivation5Str(string{/* values here */})
```

### 

```go
cdpActivation5 := shared.CreateCdpActivation5Number(float64{/* values here */})
```

### 

```go
cdpActivation5 := shared.CreateCdpActivation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpActivation5.Type {
	case shared.CdpActivation5TypeCdpActivation1:
		// cdpActivation5.CdpActivation1 is populated
	case shared.CdpActivation5TypeStr:
		// cdpActivation5.Str is populated
	case shared.CdpActivation5TypeNumber:
		// cdpActivation5.Number is populated
	case shared.CdpActivation5TypeBoolean:
		// cdpActivation5.Boolean is populated
}
```
