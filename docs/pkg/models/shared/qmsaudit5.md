# QmsAudit5


## Supported Types

### QmsAudit1

```go
qmsAudit5 := shared.CreateQmsAudit5QmsAudit1(shared.QmsAudit1{/* values here */})
```

### 

```go
qmsAudit5 := shared.CreateQmsAudit5Str(string{/* values here */})
```

### 

```go
qmsAudit5 := shared.CreateQmsAudit5Number(float64{/* values here */})
```

### 

```go
qmsAudit5 := shared.CreateQmsAudit5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsAudit5.Type {
	case shared.QmsAudit5TypeQmsAudit1:
		// qmsAudit5.QmsAudit1 is populated
	case shared.QmsAudit5TypeStr:
		// qmsAudit5.Str is populated
	case shared.QmsAudit5TypeNumber:
		// qmsAudit5.Number is populated
	case shared.QmsAudit5TypeBoolean:
		// qmsAudit5.Boolean is populated
}
```
