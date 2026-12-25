# MetadataMetadata5


## Supported Types

### MetadataMetadata1

```go
metadataMetadata5 := shared.CreateMetadataMetadata5MetadataMetadata1(shared.MetadataMetadata1{/* values here */})
```

### 

```go
metadataMetadata5 := shared.CreateMetadataMetadata5Str(string{/* values here */})
```

### 

```go
metadataMetadata5 := shared.CreateMetadataMetadata5Number(float64{/* values here */})
```

### 

```go
metadataMetadata5 := shared.CreateMetadataMetadata5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch metadataMetadata5.Type {
	case shared.MetadataMetadata5TypeMetadataMetadata1:
		// metadataMetadata5.MetadataMetadata1 is populated
	case shared.MetadataMetadata5TypeStr:
		// metadataMetadata5.Str is populated
	case shared.MetadataMetadata5TypeNumber:
		// metadataMetadata5.Number is populated
	case shared.MetadataMetadata5TypeBoolean:
		// metadataMetadata5.Boolean is populated
}
```
