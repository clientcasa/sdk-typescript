# EventDayList

## Example Usage

```typescript
import { EventDayList } from "@clientcasa/sdk/models";

let value: EventDayList = {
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
| `data`                                                | [models.EventDay](../models/event-day.md)[]           | :heavy_check_mark:                                    | N/A                                                   |
| `pagination`                                          | [models.PaginationMeta](../models/pagination-meta.md) | :heavy_check_mark:                                    | N/A                                                   |