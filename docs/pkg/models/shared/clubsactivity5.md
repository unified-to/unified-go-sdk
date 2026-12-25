# ClubsActivity5


## Supported Types

### ClubsActivity1

```go
clubsActivity5 := shared.CreateClubsActivity5ClubsActivity1(shared.ClubsActivity1{/* values here */})
```

### 

```go
clubsActivity5 := shared.CreateClubsActivity5Str(string{/* values here */})
```

### 

```go
clubsActivity5 := shared.CreateClubsActivity5Number(float64{/* values here */})
```

### 

```go
clubsActivity5 := shared.CreateClubsActivity5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsActivity5.Type {
	case shared.ClubsActivity5TypeClubsActivity1:
		// clubsActivity5.ClubsActivity1 is populated
	case shared.ClubsActivity5TypeStr:
		// clubsActivity5.Str is populated
	case shared.ClubsActivity5TypeNumber:
		// clubsActivity5.Number is populated
	case shared.ClubsActivity5TypeBoolean:
		// clubsActivity5.Boolean is populated
}
```
