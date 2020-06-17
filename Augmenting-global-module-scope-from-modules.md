Module augmentations look like plain old ambient module declarations (i.e the declare module "foo" {} syntax), and are directly nested either your own modules , or in another top level ambient external module.

The global scope can be augmented from modules using a `declare global` declarations.

```typescript
declare global{
interface Array<T>{
mapToNumbers():numberp[]
}
}

Array.prototype.mapToNumbers=function(){/*.....*/}
```