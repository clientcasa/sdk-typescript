# ListCreditNotesResponse

## Example Usage

```typescript
import { ListCreditNotesResponse } from "@clientcasa/sdk/models/operations";

let value: ListCreditNotesResponse = {
  result: {
    data: [],
    pagination: {
      page: 699626,
      pageSize: 189489,
      total: 527175,
      totalPages: 874387,
      hasMore: false,
    },
  },
};
```

## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `result`                                                  | [models.CreditNoteList](../../models/credit-note-list.md) | :heavy_check_mark:                                        | N/A                                                       |