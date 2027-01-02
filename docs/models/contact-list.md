# ContactList

## Example Usage

```typescript
import { ContactList } from "@clientcasa/sdk/models";

let value: ContactList = {
  data: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      name: "<value>",
      email: "Stephanie44@gmail.com",
      phone: "827.786.0189 x21064",
      title: null,
      role: "other",
      isPrimary: true,
      clientId: "550e8400-e29b-41d4-a716-446655440000",
      sourceSubmissionId: "550e8400-e29b-41d4-a716-446655440000",
      createdAt: new Date("2025-05-06T12:30:51.036Z"),
      updatedAt: new Date("2027-04-26T22:42:52.837Z"),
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
| `data`                                                | [models.Contact](../models/contact.md)[]              | :heavy_check_mark:                                    | N/A                                                   |
| `pagination`                                          | [models.PaginationMeta](../models/pagination-meta.md) | :heavy_check_mark:                                    | N/A                                                   |