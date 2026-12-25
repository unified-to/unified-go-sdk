# ClubsGroupMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
clubsGroupMapped := shared.CreateClubsGroupMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
clubsGroupMapped := shared.CreateClubsGroupMappedStr(string{/* values here */})
```

### 

```go
clubsGroupMapped := shared.CreateClubsGroupMappedNumber(float64{/* values here */})
```

### 

```go
clubsGroupMapped := shared.CreateClubsGroupMappedBoolean(bool{/* values here */})
```

### 

```go
clubsGroupMapped := shared.CreateClubsGroupMappedArrayOfClubsGroup5([]shared.ClubsGroup5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsGroupMapped.Type {
	case shared.ClubsGroupMappedTypeMapOfAny:
		// clubsGroupMapped.MapOfAny is populated
	case shared.ClubsGroupMappedTypeStr:
		// clubsGroupMapped.Str is populated
	case shared.ClubsGroupMappedTypeNumber:
		// clubsGroupMapped.Number is populated
	case shared.ClubsGroupMappedTypeBoolean:
		// clubsGroupMapped.Boolean is populated
	case shared.ClubsGroupMappedTypeArrayOfClubsGroup5:
		// clubsGroupMapped.ArrayOfClubsGroup5 is populated
}
```
