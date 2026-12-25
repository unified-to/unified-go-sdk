# RepoRepositoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
repoRepositoryMapped := shared.CreateRepoRepositoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
repoRepositoryMapped := shared.CreateRepoRepositoryMappedStr(string{/* values here */})
```

### 

```go
repoRepositoryMapped := shared.CreateRepoRepositoryMappedNumber(float64{/* values here */})
```

### 

```go
repoRepositoryMapped := shared.CreateRepoRepositoryMappedBoolean(bool{/* values here */})
```

### 

```go
repoRepositoryMapped := shared.CreateRepoRepositoryMappedArrayOfRepoRepository5([]shared.RepoRepository5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoRepositoryMapped.Type {
	case shared.RepoRepositoryMappedTypeMapOfAny:
		// repoRepositoryMapped.MapOfAny is populated
	case shared.RepoRepositoryMappedTypeStr:
		// repoRepositoryMapped.Str is populated
	case shared.RepoRepositoryMappedTypeNumber:
		// repoRepositoryMapped.Number is populated
	case shared.RepoRepositoryMappedTypeBoolean:
		// repoRepositoryMapped.Boolean is populated
	case shared.RepoRepositoryMappedTypeArrayOfRepoRepository5:
		// repoRepositoryMapped.ArrayOfRepoRepository5 is populated
}
```
