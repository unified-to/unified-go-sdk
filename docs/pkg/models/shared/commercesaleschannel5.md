# CommerceSaleschannel5


## Supported Types

### CommerceSaleschannel1

```go
commerceSaleschannel5 := shared.CreateCommerceSaleschannel5CommerceSaleschannel1(shared.CommerceSaleschannel1{/* values here */})
```

### 

```go
commerceSaleschannel5 := shared.CreateCommerceSaleschannel5Str(string{/* values here */})
```

### 

```go
commerceSaleschannel5 := shared.CreateCommerceSaleschannel5Number(float64{/* values here */})
```

### 

```go
commerceSaleschannel5 := shared.CreateCommerceSaleschannel5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceSaleschannel5.Type {
	case shared.CommerceSaleschannel5TypeCommerceSaleschannel1:
		// commerceSaleschannel5.CommerceSaleschannel1 is populated
	case shared.CommerceSaleschannel5TypeStr:
		// commerceSaleschannel5.Str is populated
	case shared.CommerceSaleschannel5TypeNumber:
		// commerceSaleschannel5.Number is populated
	case shared.CommerceSaleschannel5TypeBoolean:
		// commerceSaleschannel5.Boolean is populated
}
```
