# ClubsEventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
clubsEventMapped := shared.CreateClubsEventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
clubsEventMapped := shared.CreateClubsEventMappedStr(string{/* values here */})
```

### 

```go
clubsEventMapped := shared.CreateClubsEventMappedNumber(float64{/* values here */})
```

### 

```go
clubsEventMapped := shared.CreateClubsEventMappedBoolean(bool{/* values here */})
```

### 

```go
clubsEventMapped := shared.CreateClubsEventMappedArrayOfClubsEvent5([]shared.ClubsEvent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsEventMapped.Type {
	case shared.ClubsEventMappedTypeMapOfAny:
		// clubsEventMapped.MapOfAny is populated
	case shared.ClubsEventMappedTypeStr:
		// clubsEventMapped.Str is populated
	case shared.ClubsEventMappedTypeNumber:
		// clubsEventMapped.Number is populated
	case shared.ClubsEventMappedTypeBoolean:
		// clubsEventMapped.Boolean is populated
	case shared.ClubsEventMappedTypeArrayOfClubsEvent5:
		// clubsEventMapped.ArrayOfClubsEvent5 is populated
}
```
