# TodoCommandResult

## Example Usage

```typescript
import { TodoCommandResult } from "@clientcasa/sdk/models";

let value: TodoCommandResult = {
  todoId: "550e8400-e29b-41d4-a716-446655440000",
  eventId: "550e8400-e29b-41d4-a716-446655440000",
  revision: 101620,
  status: "<value>",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            | Example                                                                |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `todoId`                                                               | *string*                                                               | :heavy_check_mark:                                                     | UUID v4                                                                | 550e8400-e29b-41d4-a716-446655440000                                   |
| `eventId`                                                              | *string*                                                               | :heavy_check_mark:                                                     | UUID v4                                                                | 550e8400-e29b-41d4-a716-446655440000                                   |
| `revision`                                                             | *number*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |                                                                        |
| `status`                                                               | *string*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |                                                                        |
| `billing`                                                              | [models.Billing](../models/billing.md)                                 | :heavy_minus_sign:                                                     | Left out when the owner turned off Invoices and payments for this app. |                                                                        |