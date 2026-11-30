# ListTransactionsResponse

## Example Usage

```typescript
import { ListTransactionsResponse } from "@clientcasa/sdk/models/operations";

let value: ListTransactionsResponse = {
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

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `result`                                                   | [models.TransactionList](../../models/transaction-list.md) | :heavy_check_mark:                                         | N/A                                                        |