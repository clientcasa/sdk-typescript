# ListCalendarEventsResponse

## Example Usage

```typescript
import { ListCalendarEventsResponse } from "@clientcasa/sdk/models/operations";

let value: ListCalendarEventsResponse = {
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

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `result`                                                        | [models.CalendarEventList](../../models/calendar-event-list.md) | :heavy_check_mark:                                              | N/A                                                             |