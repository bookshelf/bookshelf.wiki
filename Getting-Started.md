## Welcome to BookShelf.js!

Thanks for investigating / choosing bookshelf. To make it easier to get started we'll provide a few "recipes" for common tasks here. Feel free to edit this page and add / link to your own recipes.

If you haven't setup a database yet, see the [Prerequisites](#prerequisites) for an example with SQLite3, which is very easy to start with and can easily be adapted for MySQL or PostgreSQL later.

Here we go:

## Bookshelf QuickStart Guide

Once you've got some database structure, Getting Started with Bookshelf is fairly easy.
Although the API syntax may be unfamiliar to you, it's very consistent, so it's quick to learn.

### Connecting & Basic Configuration

```javascript
'use strict';

var Bookshelf = require('bookshelf')
  ;

var Sqlite3 = Bookshelf.initialize({
  client: 'sqlite3',
  connection: {
    filename: 'test.sqlite3'
  }
});

var Users = Sqlite3.Model.extend({
  tableName: 'users'
});
```

### General Usage

Generally the format of the API follows this example:

```javascript
<<Model>>
  .<<operation>>(<<params>>)
  .<<chainedOperation>>()
  .then(<<callback>>, <<errback>>);
```

### Reading Records

```javascript
Users.collection().fetch().then(function (collection) {
  collection.forEach(function (item) {
    console.log(JSON.stringify(item, null, '  '));
  });
});
```

### Querying a Specific Record

```javascript
Users.collection().query(function (qb) {
  qb.where('id', '=', 'foobar@gmail.com');
}).fetchOne().then(function (item) {
  console.log(JSON.stringify(item, null, '  '));
});
```

### Inserting a New Record

```javascript
  Users.forge({ id: 'foobar@gmail.com' }).save({ salt: 'yayaya' }, { method: 'insert' }).then(function () {
    Users.collection().fetch().then(function (collection) {
      collection.forEach(function (item) {
        console.log(JSON.stringify(item, null, '  '));
      });
    });
  }, function () {
    console.log('had error');
  });
```

### Detailed Reference

Also, checkout [bookshelfjs.org](http://bookshelfjs.org) for excellent reference material.

## Prerequisites

### Install SQLite3

You can use any of **MySQL**, **PostgreSQL**, or **SQLite3**, but for this example we'll use `sqlite3` because it's easy to get up and running with minimal setup and configuration.

Test to see if you have sqlite3 installed with

```bash
sqlite3 --version
```

If you get an error or a version less than **3.7.13**, you should install it as appropriate for your system.

**Ubuntu / Debian**:
```bash
sudo apt-get install -y \
  sqlite3 \
  libsqlite3-dev
```

**OS X**:
```bash
brew install sqlite3
```

### Create a Table

Here we have a file `init.sql` which contains some very basic SQL for creating a users table:

**init.sql**
```sql
CREATE TABLE IF NOT EXISTS users (
  id
, salt
, secret
);
CREATE UNIQUE INDEX pk_index ON users ( id );
INSERT INTO users (id, secret, salt) VALUES (
  'foobar@gmail.com'
, 'berdrackearfsplatinvolfenyastnerickder'
, 'c6c272e4cf08d3e83cc9ddffa59'
);
```

Once you've created that file you can create a database like so:

```bash
sqlite3 test.sqlite3 < init.sql
```