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
			ID:                  unifiedgosdk.Pointer("6a4c8653-1782-4abb-9cc4-b9d8ff3556db"),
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
			UpdatedAt: types.MustNewTimeFromString("2023-08-21T15:18:15.146Z"),
		},
		ConnectionID: "<id>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.AccountingAccount != nil {
		// handle response
	}
}

```
<!-- End SDK Example Usage [usage] -->