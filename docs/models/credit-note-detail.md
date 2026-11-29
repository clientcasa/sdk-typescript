# CreditNoteDetail

## Example Usage

```typescript
import { CreditNoteDetail } from "@clientcasa/sdk/models";

let value: CreditNoteDetail = {
  id: "550e8400-e29b-41d4-a716-446655440000",
  creditNoteNumber: "<value>",
  clientId: "550e8400-e29b-41d4-a716-446655440000",
  businessId: "550e8400-e29b-41d4-a716-446655440000",
  issueDate: new Date("2025-05-27"),
  status: "draft",
  reason: "<value>",
  currency: "Pound Sterling",
  subtotal: 3229.98,
  discountAmount: 1259.59,
  taxAmount: 1552.19,
  total: 2951.2,
  createdAt: new Date("2025-05-19T01:30:41.668Z"),
  updatedAt: new Date("2026-06-17T12:22:27.165Z"),
  applications: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      invoiceId: "550e8400-e29b-41d4-a716-446655440000",
      amount: 8000.77,
      taxAmount: 7726.61,
      appliedAt: new Date("2026-06-11T16:53:43.867Z"),
      unappliedAt: new Date("2025-02-08T07:03:10.273Z"),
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