# ClientUpdate

## Example Usage

```typescript
import { ClientUpdate } from "@clientcasa/sdk/models";

let value: ClientUpdate = {};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `name`                                                                      | *string*                                                                    | :heavy_minus_sign:                                                          | N/A                                                                         |
| `status`                                                                    | [models.ClientUpdateStatus](../models/client-update-status.md)              | :heavy_minus_sign:                                                          | N/A                                                                         |
| `notes`                                                                     | *string*                                                                    | :heavy_minus_sign:                                                          | N/A                                                                         |
| `address`                                                                   | [models.ClientUpdateAddress](../models/client-update-address.md)            | :heavy_minus_sign:                                                          | Provide only the address fields to change. Set a field to null to clear it. |
| `taxSettings`                                                               | [models.ClientTaxSettings](../models/client-tax-settings.md)                | :heavy_minus_sign:                                                          | N/A                                                                         |
| `invoiceRemindersEnabled`                                                   | *boolean*                                                                   | :heavy_minus_sign:                                                          | N/A                                                                         |
| `attachInvoicePdf`                                                          | *boolean*                                                                   | :heavy_minus_sign:                                                          | N/A                                                                         |
| `attachReceiptPdf`                                                          | *boolean*                                                                   | :heavy_minus_sign:                                                          | N/A                                                                         |