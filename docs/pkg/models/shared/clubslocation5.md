# ClubsLocation5


## Supported Types

### ClubsLocation1

```go
clubsLocation5 := shared.CreateClubsLocation5ClubsLocation1(shared.ClubsLocation1{/* values here */})
```

### 

```go
clubsLocation5 := shared.CreateClubsLocation5Str(string{/* values here */})
```

### 

```go
clubsLocation5 := shared.CreateClubsLocation5Number(float64{/* values here */})
```

### 

```go
clubsLocation5 := shared.CreateClubsLocation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsLocation5.Type {
	case shared.ClubsLocation5TypeClubsLocation1:
		// clubsLocation5.ClubsLocation1 is populated
	case shared.ClubsLocation5TypeStr:
		// clubsLocation5.Str is populated
	case shared.ClubsLocation5TypeNumber:
		// clubsLocation5.Number is populated
	case shared.ClubsLocation5TypeBoolean:
		// clubsLocation5.Boolean is populated
}
```
