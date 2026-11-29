# ListPayoutsResponse

## Example Usage

```typescript
import { ListPayoutsResponse } from "@clientcasa/sdk/models/operations";

let value: ListPayoutsResponse = {
  result: {
    data: [],
    pagination: {
      page: 699626,
      pageSize: 189489,
      total: 527175,
      totalPages: 874387,
      hasMore: false,
    },
  },
};
```

## Fields

| Field                                            | Type                                             | Required                                         | Description                                      |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| `result`                                         | [models.PayoutList](../../models/payout-list.md) | :heavy_check_mark:                               | N/A                                              |