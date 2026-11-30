# ListClientsResponse

## Example Usage

```typescript
import { ListClientsResponse } from "@clientcasa/sdk/models/operations";

let value: ListClientsResponse = {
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
| `result`                                         | [models.ClientList](../../models/client-list.md) | :heavy_check_mark:                               | N/A                                              |