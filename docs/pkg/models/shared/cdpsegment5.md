# CdpSegment5


## Supported Types

### CdpSegment1

```go
cdpSegment5 := shared.CreateCdpSegment5CdpSegment1(shared.CdpSegment1{/* values here */})
```

### 

```go
cdpSegment5 := shared.CreateCdpSegment5Str(string{/* values here */})
```

### 

```go
cdpSegment5 := shared.CreateCdpSegment5Number(float64{/* values here */})
```

### 

```go
cdpSegment5 := shared.CreateCdpSegment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpSegment5.Type {
	case shared.CdpSegment5TypeCdpSegment1:
		// cdpSegment5.CdpSegment1 is populated
	case shared.CdpSegment5TypeStr:
		// cdpSegment5.Str is populated
	case shared.CdpSegment5TypeNumber:
		// cdpSegment5.Number is populated
	case shared.CdpSegment5TypeBoolean:
		// cdpSegment5.Boolean is populated
}
```
