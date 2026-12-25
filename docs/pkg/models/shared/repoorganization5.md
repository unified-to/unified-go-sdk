# RepoOrganization5


## Supported Types

### RepoOrganization1

```go
repoOrganization5 := shared.CreateRepoOrganization5RepoOrganization1(shared.RepoOrganization1{/* values here */})
```

### 

```go
repoOrganization5 := shared.CreateRepoOrganization5Str(string{/* values here */})
```

### 

```go
repoOrganization5 := shared.CreateRepoOrganization5Number(float64{/* values here */})
```

### 

```go
repoOrganization5 := shared.CreateRepoOrganization5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoOrganization5.Type {
	case shared.RepoOrganization5TypeRepoOrganization1:
		// repoOrganization5.RepoOrganization1 is populated
	case shared.RepoOrganization5TypeStr:
		// repoOrganization5.Str is populated
	case shared.RepoOrganization5TypeNumber:
		// repoOrganization5.Number is populated
	case shared.RepoOrganization5TypeBoolean:
		// repoOrganization5.Boolean is populated
}
```
