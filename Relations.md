Relations allows easy fetching of related documents.

Let's say we have two classes `User` and `Address` and we want to create one to many relation. It means that one user can have many addresses related with it. Take a look at definition of the `Address` class.

```js
Addresses = new Mongo.Collection('addresses');

Address = Astro.Class({
  name: 'Address',
  collection: Addresses,
  fields: {
    city: 'string',
    state: 'string',
    memberId: 'string'
  }
});
```

And now the `User` class with defined relations.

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

As you can see, we defined the `addresses` relation which points to `Address` class. Now it will be possible to execute the following code.

```js
var user = Users.findOne();
users.addresses.forEach(function(address) {
  /* Do something with the address */
});
```

In the `many` relation, the `addresses` alias returns a Mongo cursor and the `one` relation returns a single document.

We also have here two extra attributes `local` and `foreign`. The `local` attribute says that any `Address` is related with the `User` by the `User`'s  `_id` attribute. While a value of the `_id` attribute will be stored in the `memberId` field, in an instance of the `Address` document.