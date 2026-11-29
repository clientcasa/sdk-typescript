# FormList

## Example Usage

```typescript
import { FormList } from "@clientcasa/sdk/models";

let value: FormList = {
  data: [],
  pagination: {
    page: 699626,
    pageSize: 189489,
    total: 527175,
    totalPages: 874387,
    hasMore: false,
  },
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `data`                                                | [models.Form](../models/form.md)[]                    | :heavy_check_mark:                                    | N/A                                                   |
| `pagination`                                          | [models.PaginationMeta](../models/pagination-meta.md) | :heavy_check_mark:                                    | N/A                                                   |