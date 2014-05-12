## Welcome to Bookshelf.js!

Thanks for investigating / choosing bookshelf. To make it easier to get started we'll provide a few "recipes" for common tasks here. Feel free to edit this page and add / link to your own recipes.

If you haven't setup a database yet, see the [Prerequisites](#prerequisites) for an example with SQLite3, which is very easy to start with and can easily be adapted for MySQL or PostgreSQL later.

Here we go:

## Bookshelf Quickstart Guide

Once you've got some database structure, Getting Started with Bookshelf is fairly easy.
Although the API syntax may be unfamiliar to you, it's very consistent, so it's quick to learn.

### Connecting & Basic Configuration

```javascript
'use strict';

var Bookshelf = require('bookshelf');

var Sqlite3 = Bookshelf.initialize({
  client: 'sqlite3',
  connection: {
    filename: 'test.sqlite3'
  }
});

var User = Sqlite3.Model.extend({
  tableName: 'users'
});
```

### General Usage

Generally the format of the API follows this example:

```javascript
<<Model>>
  .<<operation>>(<<params>>)
  .<<chainedOperation>>()
  .then(<<callback>>)
  .catch(<<errback>>);
```

### Reading Records

```javascript
return User.collection().fetch().mapThen(console.log);
```

This fetches the collection, calling [`mapThen`](http://bookshelfjs.org/#Collection-mapThen) to pass each item in the collection to `console.log`.

### Querying a Specific Record

```javascript
return new User({email: 'foobar@gmail.com'})
  .fetch()
  .then(console.log);
```

### Inserting a New Record

```javascript
return new User({email: 'foobar@gmail.com' }).save({ salt: 'yayaya' })
  .then(function () {
    console.log('Record Saved');
  })
  .catch(function (err) {
    console.error('Error Saving Record');
    console.error(err);
  });
```

### Documentation

Check out [bookshelfjs.org](http://bookshelfjs.org) for a thorough explanation of the public API methods in Bookshelf.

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
  id SERIAL PRIMARY KEY
, email
, salt
, secret
);
INSERT INTO users (email, secret, salt) VALUES (
  'foobar@gmail.com'
, 'berdrackearfsplatinvolfenyastnerickder'
, 'c6c272e4cf08d3e83cc9ddffa59'
);
```

Once you've created that file you can create a database like so:

```bash
sqlite3 test.sqlite3 < init.sql
```