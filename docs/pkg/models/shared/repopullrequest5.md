# RepoPullrequest5


## Supported Types

### RepoPullrequest1

```go
repoPullrequest5 := shared.CreateRepoPullrequest5RepoPullrequest1(shared.RepoPullrequest1{/* values here */})
```

### 

```go
repoPullrequest5 := shared.CreateRepoPullrequest5Str(string{/* values here */})
```

### 

```go
repoPullrequest5 := shared.CreateRepoPullrequest5Number(float64{/* values here */})
```

### 

```go
repoPullrequest5 := shared.CreateRepoPullrequest5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoPullrequest5.Type {
	case shared.RepoPullrequest5TypeRepoPullrequest1:
		// repoPullrequest5.RepoPullrequest1 is populated
	case shared.RepoPullrequest5TypeStr:
		// repoPullrequest5.Str is populated
	case shared.RepoPullrequest5TypeNumber:
		// repoPullrequest5.Number is populated
	case shared.RepoPullrequest5TypeBoolean:
		// repoPullrequest5.Boolean is populated
}
```
