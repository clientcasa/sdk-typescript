# CalendarEventList

## Example Usage

```typescript
import { CalendarEventList } from "@clientcasa/sdk/models";

let value: CalendarEventList = {
  data: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      title: "<value>",
      description: "through um oof whether",
      location: "<value>",
      startDateTime: new Date("2027-03-18T00:55:38.434Z"),
      endDateTime: new Date("2025-11-02T16:23:12.068Z"),
      allDay: true,
      projectId: "550e8400-e29b-41d4-a716-446655440000",
      clientId: "550e8400-e29b-41d4-a716-446655440000",
      actionable: false,
      completedAt: new Date("2026-10-10T01:53:11.547Z"),
      recurring: false,
      rrule: null,
      recurrenceEnd: new Date("2026-12-02T00:44:37.462Z"),
      source: "microsoft",
      readOnly: false,
      createdAt: new Date("2027-07-22T16:30:12.007Z"),
      updatedAt: new Date("2026-04-13T02:07:16.135Z"),
    },
  ],
  pagination: {
    page: 299018,
    pageSize: 331897,
    total: 615983,
    totalPages: 226919,
    hasMore: true,
  },
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `data`                                                | [models.CalendarEvent](../models/calendar-event.md)[] | :heavy_check_mark:                                    | N/A                                                   |
| `pagination`                                          | [models.PaginationMeta](../models/pagination-meta.md) | :heavy_check_mark:                                    | N/A                                                   |