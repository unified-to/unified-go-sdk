# ClubsMember5


## Supported Types

### ClubsMember1

```go
clubsMember5 := shared.CreateClubsMember5ClubsMember1(shared.ClubsMember1{/* values here */})
```

### 

```go
clubsMember5 := shared.CreateClubsMember5Str(string{/* values here */})
```

### 

```go
clubsMember5 := shared.CreateClubsMember5Number(float64{/* values here */})
```

### 

```go
clubsMember5 := shared.CreateClubsMember5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch clubsMember5.Type {
	case shared.ClubsMember5TypeClubsMember1:
		// clubsMember5.ClubsMember1 is populated
	case shared.ClubsMember5TypeStr:
		// clubsMember5.Str is populated
	case shared.ClubsMember5TypeNumber:
		// clubsMember5.Number is populated
	case shared.ClubsMember5TypeBoolean:
		// clubsMember5.Boolean is populated
}
```
