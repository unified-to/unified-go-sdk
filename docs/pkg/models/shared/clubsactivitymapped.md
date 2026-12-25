# ClubsActivityMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
clubsActivityMapped := shared.CreateClubsActivityMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
clubsActivityMapped := shared.CreateClubsActivityMappedStr(string{/* values here */})
```

### 

```go
clubsActivityMapped := shared.CreateClubsActivityMappedNumber(float64{/* values here */})
```

### 

```go
clubsActivityMapped := shared.CreateClubsActivityMappedBoolean(bool{/* values here */})
```

### 

```go
clubsActivityMapped := shared.CreateClubsActivityMappedArrayOfClubsActivity5([]shared.ClubsActivity5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsActivityMapped.Type {
	case shared.ClubsActivityMappedTypeMapOfAny:
		// clubsActivityMapped.MapOfAny is populated
	case shared.ClubsActivityMappedTypeStr:
		// clubsActivityMapped.Str is populated
	case shared.ClubsActivityMappedTypeNumber:
		// clubsActivityMapped.Number is populated
	case shared.ClubsActivityMappedTypeBoolean:
		// clubsActivityMapped.Boolean is populated
	case shared.ClubsActivityMappedTypeArrayOfClubsActivity5:
		// clubsActivityMapped.ArrayOfClubsActivity5 is populated
}
```
