# ListClientsRequest

## Example Usage

```typescript
import { ListClientsRequest } from "@clientcasa/sdk/models/operations";

let value: ListClientsRequest = {};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `page`                                                                         | *number*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `pageSize`                                                                     | *number*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `status`                                                                       | [operations.ListClientsStatus](../../models/operations/list-clients-status.md) | :heavy_minus_sign:                                                             | N/A                                                                            |
| `excludeStatus`                                                                | [operations.ExcludeStatus](../../models/operations/exclude-status.md)          | :heavy_minus_sign:                                                             | N/A                                                                            |
| `name`                                                                         | *string*                                                                       | :heavy_minus_sign:                                                             | Find clients whose name contains this text.                                    |
| `sort`                                                                         | [operations.ListClientsSort](../../models/operations/list-clients-sort.md)     | :heavy_minus_sign:                                                             | N/A                                                                            |