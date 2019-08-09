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