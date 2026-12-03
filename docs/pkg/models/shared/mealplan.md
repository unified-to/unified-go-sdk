# MealPlan

the meals included in the rate

## Example Usage

```go
import (
	"github.com/unified-to/unified-go-sdk/pkg/models/shared"
)

value := shared.MealPlanRoomOnly

// Open enum: custom values can be created with a direct type cast
custom := shared.MealPlan("custom_value")
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `MealPlanRoomOnly`     | ROOM_ONLY              |
| `MealPlanBreakfast`    | BREAKFAST              |
| `MealPlanHalfBoard`    | HALF_BOARD             |
| `MealPlanFullBoard`    | FULL_BOARD             |
| `MealPlanAllInclusive` | ALL_INCLUSIVE          |
| `MealPlanOther`        | OTHER                  |