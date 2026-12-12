# AdsConversioneventCategory

What happened (purchase, lead, ...); integrations map it to the platform's standard event (e.g. Meta Purchase)

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.AdsConversioneventCategoryPurchase

// Open enum: custom values can be created with a direct type cast
custom := shared.AdsConversioneventCategory("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `AdsConversioneventCategoryPurchase`        | PURCHASE                                    |
| `AdsConversioneventCategoryLead`            | LEAD                                        |
| `AdsConversioneventCategorySignup`          | SIGNUP                                      |
| `AdsConversioneventCategoryAddToCart`       | ADD_TO_CART                                 |
| `AdsConversioneventCategoryBeginCheckout`   | BEGIN_CHECKOUT                              |
| `AdsConversioneventCategoryPageView`        | PAGE_VIEW                                   |
| `AdsConversioneventCategoryDownload`        | DOWNLOAD                                    |
| `AdsConversioneventCategorySubscribe`       | SUBSCRIBE                                   |
| `AdsConversioneventCategoryContact`         | CONTACT                                     |
| `AdsConversioneventCategoryBookAppointment` | BOOK_APPOINTMENT                            |
| `AdsConversioneventCategoryPhoneCall`       | PHONE_CALL                                  |
| `AdsConversioneventCategoryOther`           | OTHER                                       |