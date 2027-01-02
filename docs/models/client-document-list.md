# ClientDocumentList

## Example Usage

```typescript
import { ClientDocumentList } from "@clientcasa/sdk/models";

let value: ClientDocumentList = {
  data: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      kind: "smart-file",
      title: "<value>",
      status: "expired",
      contactId: "550e8400-e29b-41d4-a716-446655440000",
      clientId: "550e8400-e29b-41d4-a716-446655440000",
      projectId: "550e8400-e29b-41d4-a716-446655440000",
      engagementProjectId: "550e8400-e29b-41d4-a716-446655440000",
      isTemplate: false,
      clientUrl: "https://feline-shadowbox.com/",
      quoteConvertedAt: new Date("2026-08-13T00:26:52.009Z"),
      expiresAt: null,
      archivedAt: new Date("2026-12-14T00:31:52.464Z"),
      createdAt: new Date("2027-02-02T14:01:16.919Z"),
      updatedAt: new Date("2025-08-09T01:07:02.276Z"),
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

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `data`                                                  | [models.ClientDocument](../models/client-document.md)[] | :heavy_check_mark:                                      | N/A                                                     |
| `pagination`                                            | [models.PaginationMeta](../models/pagination-meta.md)   | :heavy_check_mark:                                      | N/A                                                     |