<!-- Start SDK Example Usage [usage] -->
```typescript
import { ClientCasa } from "@clientcasa/sdk";

const clientCasa = new ClientCasa();

async function run() {
  const result = await clientCasa.vendors.list({
    apiKey: process.env["CLIENTCASA_API_KEY"] ?? "",
  }, {
    categoryId: "550e8400-e29b-41d4-a716-446655440000",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```
<!-- End SDK Example Usage [usage] -->