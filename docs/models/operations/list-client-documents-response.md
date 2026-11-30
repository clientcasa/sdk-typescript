# ListClientDocumentsResponse

## Example Usage

```typescript
import { ListClientDocumentsResponse } from "@clientcasa/sdk/models/operations";

let value: ListClientDocumentsResponse = {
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

| Field                                                             | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `result`                                                          | [models.ClientDocumentList](../../models/client-document-list.md) | :heavy_check_mark:                                                | N/A                                                               |