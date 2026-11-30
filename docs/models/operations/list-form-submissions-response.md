# ListFormSubmissionsResponse

## Example Usage

```typescript
import { ListFormSubmissionsResponse } from "@clientcasa/sdk/models/operations";

let value: ListFormSubmissionsResponse = {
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
| `result`                                                          | [models.FormSubmissionList](../../models/form-submission-list.md) | :heavy_check_mark:                                                | N/A                                                               |