# ClubsEvent5


## Supported Types

### ClubsEvent1

```go
clubsEvent5 := shared.CreateClubsEvent5ClubsEvent1(shared.ClubsEvent1{/* values here */})
```

### 

```go
clubsEvent5 := shared.CreateClubsEvent5Str(string{/* values here */})
```

### 

```go
clubsEvent5 := shared.CreateClubsEvent5Number(float64{/* values here */})
```

### 

```go
clubsEvent5 := shared.CreateClubsEvent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsEvent5.Type {
	case shared.ClubsEvent5TypeClubsEvent1:
		// clubsEvent5.ClubsEvent1 is populated
	case shared.ClubsEvent5TypeStr:
		// clubsEvent5.Str is populated
	case shared.ClubsEvent5TypeNumber:
		// clubsEvent5.Number is populated
	case shared.ClubsEvent5TypeBoolean:
		// clubsEvent5.Boolean is populated
}
```
