# FormSubmissionList

## Example Usage

```typescript
import { FormSubmissionList } from "@clientcasa/sdk/models";

let value: FormSubmissionList = {
  data: [
    {
      id: "550e8400-e29b-41d4-a716-446655440000",
      formId: "550e8400-e29b-41d4-a716-446655440000",
      kind: "inquiry",
      status: "submitted",
      contactId: "550e8400-e29b-41d4-a716-446655440000",
      clientId: "550e8400-e29b-41d4-a716-446655440000",
      source: "<value>",
      submittedAt: new Date("2026-04-06"),
      answers: [
        {
          fieldId: "<id>",
          question: "<value>",
          answer: "<value>",
          attachments: [
            {
              id: "550e8400-e29b-41d4-a716-446655440000",
              filename: "example.file",
              mimeType: "<value>",
              filesize: 343690,
            },
          ],
        },
      ],
      createdAt: new Date("2024-01-14T09:45:08.528Z"),
      updatedAt: new Date("2025-07-23T18:38:28.054Z"),
    },
  ],
  pagination: {
    page: 699626,
    pageSize: 189489,
    total: 527175,
    totalPages: 874387,
    hasMore: false,
  },
};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `data`                                                  | [models.FormSubmission](../models/form-submission.md)[] | :heavy_check_mark:                                      | N/A                                                     |
| `pagination`                                            | [models.PaginationMeta](../models/pagination-meta.md)   | :heavy_check_mark:                                      | N/A                                                     |