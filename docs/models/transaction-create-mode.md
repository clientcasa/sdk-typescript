# TransactionCreateMode

What several assignments pay. With `each`, every one of them has the whole amount, or its own if you send one. With `split`, they share it. If you leave it out, a cost for several assignments without amounts of their own is split evenly, and everything else is `each`. The answer says which it is.

## Example Usage

```typescript
import { TransactionCreateMode } from "@clientcasa/sdk/models";

let value: TransactionCreateMode = "split";
```

## Values

```typescript
"each" | "split" | "global"
```