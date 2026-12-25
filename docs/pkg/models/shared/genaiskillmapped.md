# GenaiSkillMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiSkillMapped := shared.CreateGenaiSkillMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiSkillMapped := shared.CreateGenaiSkillMappedStr(string{/* values here */})
```

### 

```go
genaiSkillMapped := shared.CreateGenaiSkillMappedNumber(float64{/* values here */})
```

### 

```go
genaiSkillMapped := shared.CreateGenaiSkillMappedBoolean(bool{/* values here */})
```

### 

```go
genaiSkillMapped := shared.CreateGenaiSkillMappedArrayOfGenaiSkill5([]shared.GenaiSkill5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiSkillMapped.Type {
	case shared.GenaiSkillMappedTypeMapOfAny:
		// genaiSkillMapped.MapOfAny is populated
	case shared.GenaiSkillMappedTypeStr:
		// genaiSkillMapped.Str is populated
	case shared.GenaiSkillMappedTypeNumber:
		// genaiSkillMapped.Number is populated
	case shared.GenaiSkillMappedTypeBoolean:
		// genaiSkillMapped.Boolean is populated
	case shared.GenaiSkillMappedTypeArrayOfGenaiSkill5:
		// genaiSkillMapped.ArrayOfGenaiSkill5 is populated
}
```
