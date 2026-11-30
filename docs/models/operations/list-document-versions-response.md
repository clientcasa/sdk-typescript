# ListDocumentVersionsResponse

## Example Usage

```typescript
import { ListDocumentVersionsResponse } from "@clientcasa/sdk/models/operations";

let value: ListDocumentVersionsResponse = {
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

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `result`                                                            | [models.DocumentVersionList](../../models/document-version-list.md) | :heavy_check_mark:                                                  | N/A                                                                 |