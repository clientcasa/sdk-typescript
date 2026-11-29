# WebhookList

## Example Usage

```typescript
import { WebhookList } from "@clientcasa/sdk/models";

let value: WebhookList = {
  data: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      name: "<value>",
      url: "https://infinite-pronoun.info/",
      events: [
        "document_action_created",
      ],
      enabled: true,
      source: "make",
      hasSecret: true,
      lastTriggered: null,
      lastStatus: 970084,
      consecutiveFailures: 827526,
      createdAt: new Date("2026-11-04T12:24:33.184Z"),
      updatedAt: new Date("2024-11-06T19:49:14.398Z"),
    },
  ],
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
| `data`                                                | [models.Webhook](../models/webhook.md)[]              | :heavy_check_mark:                                    | N/A                                                   |
| `pagination`                                          | [models.PaginationMeta](../models/pagination-meta.md) | :heavy_check_mark:                                    | N/A                                                   |