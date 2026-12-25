# CdpSegmentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
cdpSegmentMapped := shared.CreateCdpSegmentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
cdpSegmentMapped := shared.CreateCdpSegmentMappedStr(string{/* values here */})
```

### 

```go
cdpSegmentMapped := shared.CreateCdpSegmentMappedNumber(float64{/* values here */})
```

### 

```go
cdpSegmentMapped := shared.CreateCdpSegmentMappedBoolean(bool{/* values here */})
```

### 

```go
cdpSegmentMapped := shared.CreateCdpSegmentMappedArrayOfCdpSegment5([]shared.CdpSegment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch cdpSegmentMapped.Type {
	case shared.CdpSegmentMappedTypeMapOfAny:
		// cdpSegmentMapped.MapOfAny is populated
	case shared.CdpSegmentMappedTypeStr:
		// cdpSegmentMapped.Str is populated
	case shared.CdpSegmentMappedTypeNumber:
		// cdpSegmentMapped.Number is populated
	case shared.CdpSegmentMappedTypeBoolean:
		// cdpSegmentMapped.Boolean is populated
	case shared.CdpSegmentMappedTypeArrayOfCdpSegment5:
		// cdpSegmentMapped.ArrayOfCdpSegment5 is populated
}
```
