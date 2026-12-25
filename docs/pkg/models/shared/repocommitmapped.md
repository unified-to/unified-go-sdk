# RepoCommitMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
repoCommitMapped := shared.CreateRepoCommitMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
repoCommitMapped := shared.CreateRepoCommitMappedStr(string{/* values here */})
```

### 

```go
repoCommitMapped := shared.CreateRepoCommitMappedNumber(float64{/* values here */})
```

### 

```go
repoCommitMapped := shared.CreateRepoCommitMappedBoolean(bool{/* values here */})
```

### 

```go
repoCommitMapped := shared.CreateRepoCommitMappedArrayOfRepoCommit5([]shared.RepoCommit5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoCommitMapped.Type {
	case shared.RepoCommitMappedTypeMapOfAny:
		// repoCommitMapped.MapOfAny is populated
	case shared.RepoCommitMappedTypeStr:
		// repoCommitMapped.Str is populated
	case shared.RepoCommitMappedTypeNumber:
		// repoCommitMapped.Number is populated
	case shared.RepoCommitMappedTypeBoolean:
		// repoCommitMapped.Boolean is populated
	case shared.RepoCommitMappedTypeArrayOfRepoCommit5:
		// repoCommitMapped.ArrayOfRepoCommit5 is populated
}
```
