# QmsAction5


## Supported Types

### QmsAction1

```go
qmsAction5 := shared.CreateQmsAction5QmsAction1(shared.QmsAction1{/* values here */})
```

### 

```go
qmsAction5 := shared.CreateQmsAction5Str(string{/* values here */})
```

### 

```go
qmsAction5 := shared.CreateQmsAction5Number(float64{/* values here */})
```

### 

```go
qmsAction5 := shared.CreateQmsAction5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsAction5.Type {
	case shared.QmsAction5TypeQmsAction1:
		// qmsAction5.QmsAction1 is populated
	case shared.QmsAction5TypeStr:
		// qmsAction5.Str is populated
	case shared.QmsAction5TypeNumber:
		// qmsAction5.Number is populated
	case shared.QmsAction5TypeBoolean:
		// qmsAction5.Boolean is populated
}
```
