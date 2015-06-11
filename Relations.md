**Table of content**

* [Introduction](#introduction)
* [Installation](#installation)
* [Adding relations](#adding-relations)
* [Getting related documents](#getting-related-documents)

# Introduction

The relations module enables defining relations between documents of different classes. Thanks to that, we can easily fetch related objects.

# Installation

```sh
$ meteor add jagi:astronomy-relations
```

# Adding relations

Let's say we have two classes, `User` and `Address`, and we want to create a "one-to-many" relation. It would mean that one user can have many addresses associated with them. Take a look at the definition of the `Address` class:

```js
Addresses = new Mongo.Collection('addresses');

Address = Astro.Class({
  name: 'Address',
  collection: Addresses,
  fields: {
    city: 'string',
    state: 'string',
    street: 'string',
    memberId: 'string'
  }
});
```

And now the `User` class with the defined relation:

```js
Users = new Mongo.Collection('users');

User = Astro.Class({
  name: 'User',
  collection: Users,
  fields: {
    firstName: 'string',
    lastName: 'string'
  },
  relations: {
    addresses: {
      type: 'many',
      class: 'Address',
      local: '_id',
      foreign: 'memberId'
    }
  }
});
```

As you can see, we defined the `addresses` relation which points to the `Address` class.

We also have here two extra attributes, `local` and `foreign`. The `local` attribute says that any `Address` is related with the `User` via the `User`'s  `_id` attribute. The `foreign` key specifies that the value of the `_id` attribute will be stored in the `memberId` field of instances of the `Address` document.

# Getting related documents

Having defined relations, it's possible to execute the following code:

```js
var user = Users.findOne();
users.addresses.forEach(function (address) {
  /* Do something with the address */
});
```

For the `many` relation type, the `addresses` alias returns a Mongo cursor. For `one`, it would return a single document.

# Many-to-many relations

TBD