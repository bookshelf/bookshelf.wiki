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
/** Model#invert **/

// before
const invertedModel = model.invert()
// after
const _ = require('lodash')
const invertedModel = _.invert(model.attributes)
```
```js
/** Model#keys **/

// before
const keys = model.keys()
// after
const keys = Object.keys(model.attributes)
// or
const _ = require('lodash')
const keys = _.keys(model.attributes)
```
```js
/** Model#toPairs **/

// before
const pairs = model.toPairs()
// after
const pairs = Object.entries(model.attributes)
// or
const _ = require('lodash')
const pairs = _.pairs(model.attributes)
```
```js
/** Model#values **/

// before
const values = model.values()
// after
const values = Object.values(model.attributes)
// or
const _ = require('lodash')
const values = _.values(model.attributes)
```

***
### Collection lodash methods `chain`, `difference`, `drop`, `each`, `first`, `head`, `indexOf`, `initial`, `last`, `lastIndexOf`, `max`, `maxBy`, `min`, `minBy`, `shuffle`, `size`, `tail`, `take`, `without`

Related PR: [#2002](https://github.com/bookshelf/bookshelf/pull/2002)

These methods were removed. If you relied on them you'll have to adapt your code like so:

```js
/** Collection#chain **/

// before
const value = collection.chain().moreLodashMethods().value()
// after
const _ = require('lodash')
const value = _.chain(collection.models).moreLodashMethods().value()
```
```js
/** Collection#difference **/

// before
const diff = collection.difference(otherCollection.models)
// after
const _ = require('lodash')
const diff = _.difference(collection.models, otherCollection.models)
```
```js
/** Collection#drop **/

// before
const smallerCollection = collection.drop(2)
// after
const _ = require('lodash')
const smallerCollection = _.drop(collection.models, 2)
```
```js
/** Collection#each **/

// before
collection.each(model => console.log(model.get('name')))
// after
collection.forEach(model => console.log(model.get('name')))
// or
collection.models.forEach(model => console.log(model.get('name')))
// or
const _ = require('lodash')
_.each(collection.models, model => console.log(model.get('name')))
```
```js
/** Collection#first **/

// before
const first = collection.first()
// after
const first = collection.at(0)
// or
const _ = require('lodash')
const first = _.first(collection.models)
```
```js
/** Collection#head **/

// before
const first = collection.head()
// after
const first = collection.at(0)
// or
const _ = require('lodash')
const first = _.head(collection.models)
```
```js
/** Collection#indexOf **/

// before
const modelIndex = collection.indexOf(model)
// after
const modelIndex = collection.models.indexOf(model)
// or
const _ = require('lodash')
const modelIndex = _.indexOf(collection.models, model)
```
```js
/** Collection#initial **/

// before
const smallerCollection = collection.initial()
// after
const smallerCollection = collection.slice(0, -1)
// or
const _ = require('lodash')
const smallerCollection = _.initial(collection.models)
```
```js
/** Collection#last **/

// before
const lastModel = collection.last()
// after
const lastModel = collection.slice(-1)[0]
// or
const _ = require('lodash')
const lastModel = _.last(collection.models)
```
```js
/** Collection#lastIndexOf **/

// before
const modelIndex = collection.lastIndexOf(model)
// after
const modelIndex = collection.models.lastIndexOf(model)
// or
const _ = require('lodash')
const modelIndex = _.lastIndexOf(collection.models, model)
```
```js
/** Collection#max **/

// before
const model = collection.max()
// after
const _ = require('lodash')
const model = _.max(collection.models)
```
```js
/** Collection#maxBy **/

// before
const model = collection.maxBy(model => model.get('age'))
// after
const _ = require('lodash')
const model = _.maxBy(collection.models, model => model.get('age'))
```
```js
/** Collection#min **/

// before
const model = collection.min()
// after
const _ = require('lodash')
const model = _.min(collection.models)
```
```js
/** Collection#minBy **/

// before
const model = collection.minBy(model => model.get('age'))
// after
const _ = require('lodash')
const model = _.minBy(collection.models, model => model.get('age'))
```
```js
/** Collection#shuffle **/

// before
const shuffledCollection = collection.shuffle()
// after
const _ = require('lodash')
const shuffledCollection = _.shuffle(collection.models)
```
```js
/** Collection#size **/

// before
const size = collection.size()
// after
const size = collection.length
```
```js
/** Collection#tail **/

// before
const smallerCollection = collection.tail()
// after
const smallerCollection = collection.slice(1)
// or
const _ = require('lodash')
const smallerCollection = _.tail(collection.models)
```
```js
/** Collection#take **/

// before
const smallerCollection = collection.take(2)
// after
const smallerCollection = collection.slice(0, 2)
// or
const _ = require('lodash')
const smallerCollection = _.take(collection.models, 2)
```
```js
/** Collection#without **/

// before
const smallerCollection = collection.without(model)
// after
const _ = require('lodash')
const smallerCollection = _.without(collection.models, model)
```