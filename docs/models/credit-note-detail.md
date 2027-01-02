# CreditNoteDetail

## Example Usage

```typescript
import { CreditNoteDetail } from "@clientcasa/sdk/models";

let value: CreditNoteDetail = {
  id: "550e8400-e29b-41d4-a716-446655440000",
  creditNoteNumber: "<value>",
  clientId: "550e8400-e29b-41d4-a716-446655440000",
  businessId: "550e8400-e29b-41d4-a716-446655440000",
  issueDate: new Date("2026-05-28"),
  status: "draft",
  reason: "<value>",
  currency: "Pound Sterling",
  subtotal: 3229.98,
  discountAmount: 1259.59,
  taxAmount: 1552.19,
  total: 2951.2,
  createdAt: new Date("2026-05-19T14:28:25.316Z"),
  updatedAt: new Date("2027-06-17T16:41:55.279Z"),
  applications: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      invoiceId: "550e8400-e29b-41d4-a716-446655440000",
      amount: 8000.77,
      taxAmount: 7726.61,
      appliedAt: new Date("2027-06-11T21:20:50.122Z"),
      unappliedAt: new Date("2026-02-08T22:11:58.931Z"),
    },
  ],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | UUID v4                                                                                       | 550e8400-e29b-41d4-a716-446655440000                                                          |
| `creditNoteNumber`                                                                            | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `clientId`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | UUID v4                                                                                       | 550e8400-e29b-41d4-a716-446655440000                                                          |
| `businessId`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | UUID v4                                                                                       | 550e8400-e29b-41d4-a716-446655440000                                                          |
| `issueDate`                                                                                   | [Date](../types/rfcdate.md)                                                                   | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `status`                                                                                      | [models.CreditNoteDetailStatus](../models/credit-note-detail-status.md)                       | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `reason`                                                                                      | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `currency`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `subtotal`                                                                                    | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `discountAmount`                                                                              | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `taxAmount`                                                                                   | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `total`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | ISO 8601 timestamp (UTC)                                                                      |                                                                                               |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | ISO 8601 timestamp (UTC)                                                                      |                                                                                               |
| `applications`                                                                                | [models.Application](../models/application.md)[]                                              | :heavy_check_mark:                                                                            | N/A                                                                                           |                                                                                               |