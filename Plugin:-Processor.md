## Introduction

You may need a way to override a setter for specific properties on a model, so that it does some kind of transformation to these properties whenever they are set. For example, in a model with a property like email address, you may want to ensure that when it is set, it always sets the email in lowercase so you can do valid comparisons against values stored in the database.

## Getting Started

Load the plugin on your Bookshelf instance using `bookshelf.plugin('processor')`.

You will probably also want to add some processors to the Bookshelf instance to do the actual transformations. For example, adding a processor that will cast values into Date objects:

```js
bookshelf.addProcessor('castToDate', function(value) {
  return new Date(value);
})
```

Then you can assign this processor to specific model attributes. You do this by adding the attribute name and processor to use as a key:value pair in the model's `processors` property:

```js
var MyModel = bookshelf.Model.extend({
  tableName: 'things',
  processors: {
    // loginDate is a model attribute name
    // 'castToDate' is a string representing the processor to use
    loginDate: 'castToDate'
  }
})
```

The processor to use can be a string representing the name of an already added processor or a function that accepts a single argument (the value being transformed) and returns the result of the transformation. This means that you can have your processors in their own module and then it's just a matter of requiring that module whenever it is needed on a model, so there's no need to add the processors to Bookshelf before assigning them. Some examples of using functions:

```js
var MyModel = bookshelf.Model.extend({
  tableName: 'things',
  processors: {
    loginDate: function(value) {
      return new Date(value);
    }
  }
})

// or

function castToDate(value) {
  return new Date(value);
}

var MyModel = bookshelf.Model.extend({
  tableName: 'things',
  processors: {
    loginDate: castToDate
  }
})

// or

// in a file my-processors.js
exports.castToDate = function(value) {
  return new Date(value);
}

// in a model file
var myProcessors = require('./my-processors')
var MyModel = bookshelf.Model.extend({
  tableName: 'things',
  processors: {
    loginDate: myProcessors.castToDate
  }
})
```

## Methods
#### `bookshelf.addProcessor(name, processor)`
Adds a processor to the associated Bookshelf instance. You must specify a name string and the function to add.

```js
var bookshelf = Bookshelf(knex)
bookshelf.plugin('processor')
bookshelf.addProcessor('trim', function(string) {
  return string.trim()
})
```

* Argument *{string}* `name` The name of the processor to add. This is how the processor will be identified.
* Argument *{function}* `processor` The actual processor function to add.
* Returns *{undefined}*

*****************

#### `bookshelf.removeProcessor(name)`
Removes a previously added processor from the associated Bookshelf instance. You must specify a name string. If the name doesn't match an existing processor nothing will change and no error will be emitted.

```js
var bookshelf = Bookshelf(knex)
bookshelf.plugin('processor')
bookshelf.removeProcessor('trim')
```

* Argument *{string}* `name` The name of the processor to remove. This is the same name string that was used when adding it.
* Returns *{undefined}*

*************

#### `bookshelf.removeAllProcessors()`
Removes all previously added processors from the associated Bookshelf instance. If there are no processors already then nothing will change and no error will be emitted.

```js
var bookshelf = Bookshelf(knex);
bookshelf.plugin('processor');
bookshelf.removeAllProcessors();
```

* Returns *{undefined}*