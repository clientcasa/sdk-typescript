# ListInvoicesResponse

## Example Usage

```typescript
import { ListInvoicesResponse } from "@clientcasa/sdk/models/operations";

let value: ListInvoicesResponse = {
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
| `result`                                           | [models.InvoiceList](../../models/invoice-list.md) | :heavy_check_mark:                                 | N/A                                                |