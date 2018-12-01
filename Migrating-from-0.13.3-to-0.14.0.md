### `previous()` and `previousAttributes()`

The `previous()` and `previousAttributes()` methods were changed so they are now more useful. Whenever a model is saved or destroyed the previous attributes are no longer reset back to the current attributes, meaning you can access the previous value of an attribute before the save or destroy operation.

However this is a breaking change, but since the old behavior wasn't very useful it's likely this won't cause issues for many people. In case you were using these methods previously and expect the previous attributes to equal the current attributes after a `save()` or `destroy()` call, just replace:

- `model.previousAttributes()` -> `model.attributes`
- `model.previous('attributeName')` -> `model.get('attributeName')`