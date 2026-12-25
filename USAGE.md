<!-- Start SDK Example Usage [usage] -->
```go
package main

import (
	"context"
	unifiedgosdk "github.com/unified-to/unified-go-sdk"
	"github.com/unified-to/unified-go-sdk/pkg/models/operations"
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
	"github.com/unified-to/unified-go-sdk/pkg/types"
	"log"
)

func main() {
	ctx := context.Background()

	s := unifiedgosdk.New(
		unifiedgosdk.WithSecurity("<YOUR_API_KEY_HERE>"),
	)

	res, err := s.Accounting.CreateAccountingAccount(ctx, operations.CreateAccountingAccountRequest{
		AccountingAccount: shared.AccountingAccount{
			Balance:             unifiedgosdk.Pointer[float64](12092.0),
			CreatedAt:           types.MustNewTimeFromString("2022-07-03T17:57:07.391Z"),
			Currency:            unifiedgosdk.Pointer("CAD"),
			CustomerDefinedCode: unifiedgosdk.Pointer("6170"),
			Description:         unifiedgosdk.Pointer("Comedo vilitas harum cupiditate animus quo iste."),
			ID:                  unifiedgosdk.Pointer("edb0d2e3-0423-41cd-a625-31ad3cf590e1"),
			IsPayable:           unifiedgosdk.Pointer(false),
			Metadata:            []shared.AccountingMetadata{},
			Name:                unifiedgosdk.Pointer("Savings Account"),
			Status:              shared.StatusArchived.ToPointer(),
			Taxonomy: []shared.AccountingAccountTaxonomy{
				shared.AccountingAccountTaxonomy{
					OriginalType: unifiedgosdk.Pointer("peccatus"),
					Type:         shared.AccountingAccountTaxonomyTypeSubgroup,
					Value:        "vesper",
				},
			},
			Type:      shared.TypeAccountsReceivable.ToPointer(),
			UpdatedAt: types.MustNewTimeFromString("2023-08-23T09:45:13.028Z"),
		},
		ConnectionID: "<id>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.AccountingAccount != nil {
		switch res.AccountingAccount.Mapped.Type {
		case shared.MappedTypeMapOfAny:
			// res.AccountingAccount.Mapped.MapOfAny is populated
		case shared.MappedTypeStr:
			// res.AccountingAccount.Mapped.Str is populated
		case shared.MappedTypeNumber:
			// res.AccountingAccount.Mapped.Number is populated
		case shared.MappedTypeBoolean:
			// res.AccountingAccount.Mapped.Boolean is populated
		case shared.MappedTypeArrayOf5:
			// res.AccountingAccount.Mapped.ArrayOf5 is populated
		}

	}
}

```
<!-- End SDK Example Usage [usage] -->