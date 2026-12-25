# GenaiSkill5


## Supported Types

### GenaiSkill1

```go
genaiSkill5 := shared.CreateGenaiSkill5GenaiSkill1(shared.GenaiSkill1{/* values here */})
```

### 

```go
genaiSkill5 := shared.CreateGenaiSkill5Str(string{/* values here */})
```

### 

```go
genaiSkill5 := shared.CreateGenaiSkill5Number(float64{/* values here */})
```

### 

```go
genaiSkill5 := shared.CreateGenaiSkill5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiSkill5.Type {
	case shared.GenaiSkill5TypeGenaiSkill1:
		// genaiSkill5.GenaiSkill1 is populated
	case shared.GenaiSkill5TypeStr:
		// genaiSkill5.Str is populated
	case shared.GenaiSkill5TypeNumber:
		// genaiSkill5.Number is populated
	case shared.GenaiSkill5TypeBoolean:
		// genaiSkill5.Boolean is populated
}
```
