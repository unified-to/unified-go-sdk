# CdpProfile5


## Supported Types

### CdpProfile1

```go
cdpProfile5 := shared.CreateCdpProfile5CdpProfile1(shared.CdpProfile1{/* values here */})
```

### 

```go
cdpProfile5 := shared.CreateCdpProfile5Str(string{/* values here */})
```

### 

```go
cdpProfile5 := shared.CreateCdpProfile5Number(float64{/* values here */})
```

### 

```go
cdpProfile5 := shared.CreateCdpProfile5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpProfile5.Type {
	case shared.CdpProfile5TypeCdpProfile1:
		// cdpProfile5.CdpProfile1 is populated
	case shared.CdpProfile5TypeStr:
		// cdpProfile5.Str is populated
	case shared.CdpProfile5TypeNumber:
		// cdpProfile5.Number is populated
	case shared.CdpProfile5TypeBoolean:
		// cdpProfile5.Boolean is populated
}
```
