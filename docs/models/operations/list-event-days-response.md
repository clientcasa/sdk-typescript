# ListEventDaysResponse

## Example Usage

```typescript
import { ListEventDaysResponse } from "@clientcasa/sdk/models/operations";

let value: ListEventDaysResponse = {
  result: {
    data: [
      {
        id: "550e8400-e29b-41d4-a716-446655440000",
        projectId: "550e8400-e29b-41d4-a716-446655440000",
        clientId: "550e8400-e29b-41d4-a716-446655440000",
        name: "<value>",
        date: new Date("2025-06-04"),
        status: "archived",
        ceremonyTime: null,
        eventStartTime: "<value>",
        venueTimezone: "<value>",
        venueAddress: {
          name: null,
          street: "Mante Highway",
          city: "Joanaboro",
          state: null,
          zip: "09600-9225",
          country: "Bonaire, Sint Eustatius and Saba",
        },
        venueNotes: "<value>",
        dayStartMinute: 945347,
        dayEndMinute: null,
        customAnchors: [],
        isPrimary: true,
        sortOrder: 809019,
        createdAt: new Date("2024-10-05T18:58:03.296Z"),
        updatedAt: new Date("2025-11-14T11:20:09.502Z"),
      },
    ],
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

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `result`                                              | [models.EventDayList](../../models/event-day-list.md) | :heavy_check_mark:                                    | N/A                                                   |