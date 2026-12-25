# QmsIssue5


## Supported Types

### QmsIssue1

```go
qmsIssue5 := shared.CreateQmsIssue5QmsIssue1(shared.QmsIssue1{/* values here */})
```

### 

```go
qmsIssue5 := shared.CreateQmsIssue5Str(string{/* values here */})
```

### 

```go
qmsIssue5 := shared.CreateQmsIssue5Number(float64{/* values here */})
```

### 

```go
qmsIssue5 := shared.CreateQmsIssue5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch qmsIssue5.Type {
	case shared.QmsIssue5TypeQmsIssue1:
		// qmsIssue5.QmsIssue1 is populated
	case shared.QmsIssue5TypeStr:
		// qmsIssue5.Str is populated
	case shared.QmsIssue5TypeNumber:
		// qmsIssue5.Number is populated
	case shared.QmsIssue5TypeBoolean:
		// qmsIssue5.Boolean is populated
}
```
