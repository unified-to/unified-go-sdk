# ClubsLocationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
clubsLocationMapped := shared.CreateClubsLocationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
clubsLocationMapped := shared.CreateClubsLocationMappedStr(string{/* values here */})
```

### 

```go
clubsLocationMapped := shared.CreateClubsLocationMappedNumber(float64{/* values here */})
```

### 

```go
clubsLocationMapped := shared.CreateClubsLocationMappedBoolean(bool{/* values here */})
```

### 

```go
clubsLocationMapped := shared.CreateClubsLocationMappedArrayOfClubsLocation5([]shared.ClubsLocation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsLocationMapped.Type {
	case shared.ClubsLocationMappedTypeMapOfAny:
		// clubsLocationMapped.MapOfAny is populated
	case shared.ClubsLocationMappedTypeStr:
		// clubsLocationMapped.Str is populated
	case shared.ClubsLocationMappedTypeNumber:
		// clubsLocationMapped.Number is populated
	case shared.ClubsLocationMappedTypeBoolean:
		// clubsLocationMapped.Boolean is populated
	case shared.ClubsLocationMappedTypeArrayOfClubsLocation5:
		// clubsLocationMapped.ArrayOfClubsLocation5 is populated
}
```
