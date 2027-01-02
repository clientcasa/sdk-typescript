# ListContractsResponse

## Example Usage

```typescript
import { ListContractsResponse } from "@clientcasa/sdk/models/operations";

let value: ListContractsResponse = {
  result: {
    data: [
      {
        id: "550e8400-e29b-41d4-a716-446655440000",
        contractNumber: "<value>",
        title: "<value>",
        clientId: "550e8400-e29b-41d4-a716-446655440000",
        billingContactId: "550e8400-e29b-41d4-a716-446655440000",
        projectId: "550e8400-e29b-41d4-a716-446655440000",
        sourceTemplateId: "550e8400-e29b-41d4-a716-446655440000",
        status: "expired",
        contentType: "tiptap",
        issueDate: new Date("2026-11-29"),
        effectiveDate: null,
        expirationDate: new Date("2027-07-17"),
        signedDate: new Date("2027-11-05T08:32:37.134Z"),
        currency: "Saudi Riyal",
        contractValue: 9288.27,
        signers: [
          {
            contactId: "550e8400-e29b-41d4-a716-446655440000",
            name: "<value>",
            email: "",
            role: "<value>",
            order: 934500,
            status: "<value>",
            signedAt: new Date("2027-03-21T22:25:37.693Z"),
          },
        ],
        archived: false,
        archivedAt: new Date("2025-09-15T18:25:59.920Z"),
        createdAt: new Date("2027-10-07T06:15:08.552Z"),
        updatedAt: new Date("2025-05-15T15:37:00.746Z"),
      },
    ],
    pagination: {
      page: 299018,
      pageSize: 331897,
      total: 615983,
      totalPages: 226919,
      hasMore: true,
    },
  },
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `result`                                             | [models.ContractList](../../models/contract-list.md) | :heavy_check_mark:                                   | N/A                                                  |