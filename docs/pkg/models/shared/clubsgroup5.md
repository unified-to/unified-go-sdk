# ClubsGroup5


## Supported Types

### ClubsGroup1

```go
clubsGroup5 := shared.CreateClubsGroup5ClubsGroup1(shared.ClubsGroup1{/* values here */})
```

### 

```go
clubsGroup5 := shared.CreateClubsGroup5Str(string{/* values here */})
```

### 

```go
clubsGroup5 := shared.CreateClubsGroup5Number(float64{/* values here */})
```

### 

```go
clubsGroup5 := shared.CreateClubsGroup5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsGroup5.Type {
	case shared.ClubsGroup5TypeClubsGroup1:
		// clubsGroup5.ClubsGroup1 is populated
	case shared.ClubsGroup5TypeStr:
		// clubsGroup5.Str is populated
	case shared.ClubsGroup5TypeNumber:
		// clubsGroup5.Number is populated
	case shared.ClubsGroup5TypeBoolean:
		// clubsGroup5.Boolean is populated
}
```
