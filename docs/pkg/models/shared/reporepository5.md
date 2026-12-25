# RepoRepository5


## Supported Types

### RepoRepository1

```go
repoRepository5 := shared.CreateRepoRepository5RepoRepository1(shared.RepoRepository1{/* values here */})
```

### 

```go
repoRepository5 := shared.CreateRepoRepository5Str(string{/* values here */})
```

### 

```go
repoRepository5 := shared.CreateRepoRepository5Number(float64{/* values here */})
```

### 

```go
repoRepository5 := shared.CreateRepoRepository5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoRepository5.Type {
	case shared.RepoRepository5TypeRepoRepository1:
		// repoRepository5.RepoRepository1 is populated
	case shared.RepoRepository5TypeStr:
		// repoRepository5.Str is populated
	case shared.RepoRepository5TypeNumber:
		// repoRepository5.Number is populated
	case shared.RepoRepository5TypeBoolean:
		// repoRepository5.Boolean is populated
}
```
