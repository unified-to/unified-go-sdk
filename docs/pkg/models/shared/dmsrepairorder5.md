# DmsRepairorder5


## Supported Types

### DmsRepairorder1

```go
dmsRepairorder5 := shared.CreateDmsRepairorder5DmsRepairorder1(shared.DmsRepairorder1{/* values here */})
```

### 

```go
dmsRepairorder5 := shared.CreateDmsRepairorder5Str(string{/* values here */})
```

### 

```go
dmsRepairorder5 := shared.CreateDmsRepairorder5Number(float64{/* values here */})
```

### 

```go
dmsRepairorder5 := shared.CreateDmsRepairorder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsRepairorder5.Type {
	case shared.DmsRepairorder5TypeDmsRepairorder1:
		// dmsRepairorder5.DmsRepairorder1 is populated
	case shared.DmsRepairorder5TypeStr:
		// dmsRepairorder5.Str is populated
	case shared.DmsRepairorder5TypeNumber:
		// dmsRepairorder5.Number is populated
	case shared.DmsRepairorder5TypeBoolean:
		// dmsRepairorder5.Boolean is populated
}
```
