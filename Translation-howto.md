Follow these steps to add support for another language.

1. Fork and clone the repository.

2. Copy the English translation folder.

   For example, to add Italian:

```
src/i18n/generated/en/
```

copy it to: `src/i18n/generated/it/` and write into `src/i18n/generated/it/index.ts`:

```ts
import type { Translation } from "../i18n-types";

const it: Translation = {
  // ...
};

export default it;
```

3. Run `npm run typesafe-i18n`

4. Open a pull request.

