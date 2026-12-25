# PropertyQuote5


## Supported Types

### PropertyQuote1

```go
propertyQuote5 := shared.CreatePropertyQuote5PropertyQuote1(shared.PropertyQuote1{/* values here */})
```

### 

```go
propertyQuote5 := shared.CreatePropertyQuote5Str(string{/* values here */})
```

### 

```go
propertyQuote5 := shared.CreatePropertyQuote5Number(float64{/* values here */})
```

### 

```go
propertyQuote5 := shared.CreatePropertyQuote5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyQuote5.Type {
	case shared.PropertyQuote5TypePropertyQuote1:
		// propertyQuote5.PropertyQuote1 is populated
	case shared.PropertyQuote5TypeStr:
		// propertyQuote5.Str is populated
	case shared.PropertyQuote5TypeNumber:
		// propertyQuote5.Number is populated
	case shared.PropertyQuote5TypeBoolean:
		// propertyQuote5.Boolean is populated
}
```
