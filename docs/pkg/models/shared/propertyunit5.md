# PropertyUnit5


## Supported Types

### PropertyUnit1

```go
propertyUnit5 := shared.CreatePropertyUnit5PropertyUnit1(shared.PropertyUnit1{/* values here */})
```

### 

```go
propertyUnit5 := shared.CreatePropertyUnit5Str(string{/* values here */})
```

### 

```go
propertyUnit5 := shared.CreatePropertyUnit5Number(float64{/* values here */})
```

### 

```go
propertyUnit5 := shared.CreatePropertyUnit5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyUnit5.Type {
	case shared.PropertyUnit5TypePropertyUnit1:
		// propertyUnit5.PropertyUnit1 is populated
	case shared.PropertyUnit5TypeStr:
		// propertyUnit5.Str is populated
	case shared.PropertyUnit5TypeNumber:
		// propertyUnit5.Number is populated
	case shared.PropertyUnit5TypeBoolean:
		// propertyUnit5.Boolean is populated
}
```
