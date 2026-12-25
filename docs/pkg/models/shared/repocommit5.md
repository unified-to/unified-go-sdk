# RepoCommit5


## Supported Types

### RepoCommit1

```go
repoCommit5 := shared.CreateRepoCommit5RepoCommit1(shared.RepoCommit1{/* values here */})
```

### 

```go
repoCommit5 := shared.CreateRepoCommit5Str(string{/* values here */})
```

### 

```go
repoCommit5 := shared.CreateRepoCommit5Number(float64{/* values here */})
```

### 

```go
repoCommit5 := shared.CreateRepoCommit5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoCommit5.Type {
	case shared.RepoCommit5TypeRepoCommit1:
		// repoCommit5.RepoCommit1 is populated
	case shared.RepoCommit5TypeStr:
		// repoCommit5.Str is populated
	case shared.RepoCommit5TypeNumber:
		// repoCommit5.Number is populated
	case shared.RepoCommit5TypeBoolean:
		// repoCommit5.Boolean is populated
}
```
