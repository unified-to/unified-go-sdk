# QmsInspection5


## Supported Types

### QmsInspection1

```go
qmsInspection5 := shared.CreateQmsInspection5QmsInspection1(shared.QmsInspection1{/* values here */})
```

### 

```go
qmsInspection5 := shared.CreateQmsInspection5Str(string{/* values here */})
```

### 

```go
qmsInspection5 := shared.CreateQmsInspection5Number(float64{/* values here */})
```

### 

```go
qmsInspection5 := shared.CreateQmsInspection5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsInspection5.Type {
	case shared.QmsInspection5TypeQmsInspection1:
		// qmsInspection5.QmsInspection1 is populated
	case shared.QmsInspection5TypeStr:
		// qmsInspection5.Str is populated
	case shared.QmsInspection5TypeNumber:
		// qmsInspection5.Number is populated
	case shared.QmsInspection5TypeBoolean:
		// qmsInspection5.Boolean is populated
}
```
