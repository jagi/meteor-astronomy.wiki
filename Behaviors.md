**Table of content**

* [Introduction](#introduction)
* [Installation](#installation)
* [Adding behaviors](#adding-behaviors)
* [Writing behaviors](#writing-behaviors)
* [Behaviors list](#behaviors-list)
  * [timestamp](#timestamp)
  * [slug](#slug)
  * [sort](#sort)
  * [softremove](#softremove)

# Introduction

Behaviors module is a nice way of reusing your code for more than one class. If you have similar features in two or more classes, you should consider creating behavior for a such feature. An example of good behavior can be `createdAt` and `updateAt` fields which should be filled with the current date on document's save and on every document's update. And it's why we've created `timestamp` behavior for that purpose.

# Installation

In the most cases you aren't going to need to add the behavior module directly to your project. Instead the particular behavior will be included in the module for you.

```sh
$ meteor add jagi:astronomy-behaviors
```

# Adding behaviors

Let's see how to add behavior to our class.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  behaviors: ['timestamp']
});
```

We can also pass options to behavior, if it accepts any.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  behaviors: {
    'timestamp': {
      createdFieldName: 'created'
    }
  }
});
```

# Writing behaviors

We will describe process of creating a behavior on the example of the simplified `timestamp` behavior.

```js
Astro.createBehavior({
  name: 'timestamp',
  events: {
    addbehavior: function(behaviorData) {
      var Class = this;

      // Add fields to the Class.
      Class.addFields({
        createdAt: {
          type: 'date',
          default: null
        },
        updatedAt: {
          type: 'date',
          default: null
        }
      });

      // Update the "createdAt" and "updatedAt" fields in proper events.
      Class.addEvents({
        beforeInsert: function() {
          this.createdAt = new Date();
        },
        beforeUpdate: function() {
          this.updatedAt = new Date();
        }
      });
    },
    initclass: function(schemaDefinition) {},
    initinstance: function(attrs) {}
  }
});
```

As you can see in the example above we have three events.

The `addbehavior` event is called on a behavior initialization. When defining behaviors in a class schema, you can pass some options to the behavior. Those options are available as the first argument of the `addbehavior` event handler.

Next event is `initclass`. It's called during a class creation in the context of this class.

The last event is `initinstance`. It's called during an instance creation in the context of this instance.

# Behaviors list

## timestamp

You can add the [timestamp](https://github.com/jagi/meteor-astronomy-timestamp-behavior) behavior using following command:

```sh
$ meteor add jagi:astronomy-timestamp-behavior
```

## slug

You can add the [slug](https://github.com/jagi/meteor-astronomy-slug-behavior) behavior using following command:

```sh
$ meteor add jagi:astronomy-slug-behavior
```

## sort

You can add the [sort](https://github.com/jagi/meteor-astronomy-sort-behavior) behavior using following command:

```sh
$ meteor add jagi:astronomy-sort-behavior
```

## softremove

You can add the [softremove](https://github.com/jagi/meteor-astronomy-softremove-behavior) behavior using following command:

```sh
$ meteor add jagi:astronomy-softremove-behavior
```