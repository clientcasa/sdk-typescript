# ListVenuesResponse

## Example Usage

```typescript
import { ListVenuesResponse } from "@clientcasa/sdk/models/operations";

let value: ListVenuesResponse = {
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

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `result`                                       | [models.VenueList](../../models/venue-list.md) | :heavy_check_mark:                             | N/A                                            |