# ListWebhooksResponse

## Example Usage

```typescript
import { ListWebhooksResponse } from "@clientcasa/sdk/models/operations";

let value: ListWebhooksResponse = {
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
| `result`                                           | [models.WebhookList](../../models/webhook-list.md) | :heavy_check_mark:                                 | N/A                                                |