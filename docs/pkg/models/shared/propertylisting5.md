# PropertyListing5


## Supported Types

### PropertyListing1

```go
propertyListing5 := shared.CreatePropertyListing5PropertyListing1(shared.PropertyListing1{/* values here */})
```

### 

```go
propertyListing5 := shared.CreatePropertyListing5Str(string{/* values here */})
```

### 

```go
propertyListing5 := shared.CreatePropertyListing5Number(float64{/* values here */})
```

### 

```go
propertyListing5 := shared.CreatePropertyListing5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyListing5.Type {
	case shared.PropertyListing5TypePropertyListing1:
		// propertyListing5.PropertyListing1 is populated
	case shared.PropertyListing5TypeStr:
		// propertyListing5.Str is populated
	case shared.PropertyListing5TypeNumber:
		// propertyListing5.Number is populated
	case shared.PropertyListing5TypeBoolean:
		// propertyListing5.Boolean is populated
}
```
