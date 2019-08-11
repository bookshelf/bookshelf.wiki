### Processor plugin

Related PR: [#2000](https://github.com/bookshelf/bookshelf/pull/2000)

The `processor` plugin was removed from core Bookshelf and moved to its own separate package and repository. You can find it in [bookshelf/processor-plugin](https://github.com/bookshelf/processor-plugin).

To migrate to the new package install it with:

    npm install bookshelf-processor-plugin

and then:

    // Replace this
    bookshelf.plugin('processor')

    // With this
    bookshelf.plugin('bookshelf-processor-plugin')

***
### Case Converter plugin

Related PR: [#2000](https://github.com/bookshelf/bookshelf/pull/2000)

The `case-converter` plugin was removed from core Bookshelf and moved to its own separate package and repository. You can find it in [bookshelf/case-converter-plugin](https://github.com/bookshelf/case-converter-plugin).

To migrate to the new package install it with:

    npm install bookshelf-case-converter-plugin

and then:

    // Replace this
    bookshelf.plugin('case-converter')

    // With this
    bookshelf.plugin('bookshelf-case-converter-plugin')

***
### Virtuals plugin

Related PR: [#2000](https://github.com/bookshelf/bookshelf/pull/2000)

The `virtuals` plugin was removed from core Bookshelf and moved to its own separate package and repository. You can find it in [bookshelf/virtuals-plugin](https://github.com/bookshelf/virtuals-plugin).

To migrate to the new package install it with:

    npm install bookshelf-virtuals-plugin

and then:

    // Replace this
    bookshelf.plugin('virtuals')

    // With this
    bookshelf.plugin('bookshelf-virtuals-plugin')

***
### Collection#where()

Related PR: [#2001](https://github.com/bookshelf/bookshelf/pull/2001)

This method was changed so that instead of simply filtering the existing models already loaded in the collection it will constrain any subsequent fetch queries. This makes it behave like `Model#where()` and the method signature is exactly the same.

If you were relying on the previous behavior you can achieve the same results with:

```js
// Before
const someModels = myCollection.where({ name: 'Bob' })
const otherModels = myCollection.where({ name: 'Bob', age: 35 })

// After
const someModels = myCollection.filter(model => model.get('name') === 'Bob')
const someModels = myCollection.filter(model => {
  return model.get('name') === 'Bob' && model.get('age') === 35
})
```

***
### Collection#findWhere()

Related PR: [#2001](https://github.com/bookshelf/bookshelf/pull/2001)

This method was removed. If you were relying on it you can achieve the same results with:

```js
// Before
const someModels = myCollection.findWhere({ name: 'Bob' })

// After
const someModels = myCollection.find(model => model.get('name') === 'Bob')
```

***
### Model lodash methods `invert`, `keys`, `toPairs`, `values`

Related PR: [#2002](https://github.com/bookshelf/bookshelf/pull/2002)

These methods were removed. If you relied on them you'll have to adapt your code like so:

```js
/*** Before ***/

// Model#invert
const invertedModel = model.invert()
// Model#keys
const keys = model.keys()
// Model#toPairs
const pairs = model.toPairs()
// Model#values
const values = model.values()

/*** After ***/

const _ = require('lodash')

// Model#invert
const invertedModel = _.invert(model.attributes)

// Model#keys
const keys = Object.keys(model.attributes)
// or
const keys = _.keys(model.attributes)

// Model#toPairs
const pairs = Object.entries(model.attributes)
// or
const pairs = _.pairs(model.attributes)

// Model#values
const values = Object.values(model.attributes)
// or
const values = _.values(model.attributes)