# ClubsMemberMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
clubsMemberMapped := shared.CreateClubsMemberMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
clubsMemberMapped := shared.CreateClubsMemberMappedStr(string{/* values here */})
```

### 

```go
clubsMemberMapped := shared.CreateClubsMemberMappedNumber(float64{/* values here */})
```

### 

```go
clubsMemberMapped := shared.CreateClubsMemberMappedBoolean(bool{/* values here */})
```

### 

```go
clubsMemberMapped := shared.CreateClubsMemberMappedArrayOfClubsMember5([]shared.ClubsMember5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsMemberMapped.Type {
	case shared.ClubsMemberMappedTypeMapOfAny:
		// clubsMemberMapped.MapOfAny is populated
	case shared.ClubsMemberMappedTypeStr:
		// clubsMemberMapped.Str is populated
	case shared.ClubsMemberMappedTypeNumber:
		// clubsMemberMapped.Number is populated
	case shared.ClubsMemberMappedTypeBoolean:
		// clubsMemberMapped.Boolean is populated
	case shared.ClubsMemberMappedTypeArrayOfClubsMember5:
		// clubsMemberMapped.ArrayOfClubsMember5 is populated
}
```
