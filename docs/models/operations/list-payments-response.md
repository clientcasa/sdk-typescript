# ListPaymentsResponse

## Example Usage

```typescript
import { ListPaymentsResponse } from "@clientcasa/sdk/models/operations";

let value: ListPaymentsResponse = {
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

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `result`                                           | [models.PaymentList](../../models/payment-list.md) | :heavy_check_mark:                                 | N/A                                                |