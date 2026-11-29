# ListCatalogItemsResponse

## Example Usage

```typescript
import { ListCatalogItemsResponse } from "@clientcasa/sdk/models/operations";

let value: ListCatalogItemsResponse = {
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

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `result`                                                    | [models.CatalogItemList](../../models/catalog-item-list.md) | :heavy_check_mark:                                          | N/A                                                         |