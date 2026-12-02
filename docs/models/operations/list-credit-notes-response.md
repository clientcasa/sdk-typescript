# ListCreditNotesResponse

## Example Usage

```typescript
import { ListCreditNotesResponse } from "@clientcasa/sdk/models/operations";

let value: ListCreditNotesResponse = {
  result: {
    data: [],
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

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `result`                                                  | [models.CreditNoteList](../../models/credit-note-list.md) | :heavy_check_mark:                                        | N/A                                                       |