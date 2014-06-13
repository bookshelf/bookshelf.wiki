If `visible` or `hidden` attributes are defined on the model as arrays, the specified fields are hidden / shown as appropriate when calling `toJSON`.

See [#187](https://github.com/tgriesser/bookshelf/pull/187)

```javascript
var Bookshelf = require('bookshelf')
  , Db = {}
  , Orm
  ;

Orm = Bookshelf.initialize({
  client: 'postgresql',
  connection: {
    host     : 'example.com',
    port     : '5432',
    user     : 'someuser',
    password : 'somesecret',
    database : 'dev',
    charset  : 'UTF8_GENERAL_CI'
  }
});

require('bookshelf/plugins/visibility')(Orm);

Db.Users = Orm.Model.extend({
  tableName: 'users'
, hidden: ['password', 'salt', 'secret', 'hashtype']
});
```

Using `visible` will whitelist and only those attributes will serialize. Using `hidden` will blacklist only those fields will be hidden. If both are specified then it will be whitelist by default, but `hidden` will override fields in `visible`.