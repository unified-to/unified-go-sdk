# PropertyBuilding5


## Supported Types

### PropertyBuilding1

```go
propertyBuilding5 := shared.CreatePropertyBuilding5PropertyBuilding1(shared.PropertyBuilding1{/* values here */})
```

### 

```go
propertyBuilding5 := shared.CreatePropertyBuilding5Str(string{/* values here */})
```

### 

```go
propertyBuilding5 := shared.CreatePropertyBuilding5Number(float64{/* values here */})
```

### 

```go
propertyBuilding5 := shared.CreatePropertyBuilding5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyBuilding5.Type {
	case shared.PropertyBuilding5TypePropertyBuilding1:
		// propertyBuilding5.PropertyBuilding1 is populated
	case shared.PropertyBuilding5TypeStr:
		// propertyBuilding5.Str is populated
	case shared.PropertyBuilding5TypeNumber:
		// propertyBuilding5.Number is populated
	case shared.PropertyBuilding5TypeBoolean:
		// propertyBuilding5.Boolean is populated
}
```
