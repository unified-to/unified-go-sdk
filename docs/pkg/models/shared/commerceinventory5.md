# CommerceInventory5


## Supported Types

### CommerceInventory1

```go
commerceInventory5 := shared.CreateCommerceInventory5CommerceInventory1(shared.CommerceInventory1{/* values here */})
```

### 

```go
commerceInventory5 := shared.CreateCommerceInventory5Str(string{/* values here */})
```

### 

```go
commerceInventory5 := shared.CreateCommerceInventory5Number(float64{/* values here */})
```

### 

```go
commerceInventory5 := shared.CreateCommerceInventory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceInventory5.Type {
	case shared.CommerceInventory5TypeCommerceInventory1:
		// commerceInventory5.CommerceInventory1 is populated
	case shared.CommerceInventory5TypeStr:
		// commerceInventory5.Str is populated
	case shared.CommerceInventory5TypeNumber:
		// commerceInventory5.Number is populated
	case shared.CommerceInventory5TypeBoolean:
		// commerceInventory5.Boolean is populated
}
```
