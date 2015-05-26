**Table of content**

* [Introduction](#introduction)
* [Writing modules](#writing-modules)
* [Modules list](#modules-list)
  * [Validators](#validators)
  * [Simple validators](#simple-validators)
  * [Behaviors](#behaviors)
  * [Relations](#relations)
  * [Query builder](#query-builder)

# Introduction

Astronomy is highly modularized. Almost every Astronomy feature had been written as a module. Such approach gives a lot of flexibility when creating applications. We can choose what features do we need and add them to the project. Thanks to that, we can minimize an application size and a load time. Let's discuss some external modules that are not a part of the core Astronomy package.

# Writing modules

Any developer can write custom modules that extend Astronomy functionality. A developer can easily hook into the process of an initialization of a module, a class and an instance of the given class. Let's take a look at how the `methods` feature had been implemented. The `methods` module is responsible for adding methods to our classes.

```js
Post = Astro.Class(
  /* ... */
  methods: {
    /* Your methods */
  }
);

// Or.

Post.addMethods({
  /* Your methods */
});
```

Below is almost entire code of the `methods` module. We will investigate what it does.

```js
var methods = {};

methods.hasMethod = function(methodName) {
  // Check if the method name is a string.
  checks.methodName.call(this, methodName);

  return _.has(this.schema.methods, methodName);
};

methods.getMethod = function(methodName) {
  // Check if the method name is a string.
  checks.methodName.call(this, methodName);

  return this.schema.methods[methodName];
};

methods.getMethods = function() {
  return this.schema.methods;
};

methods.addMethod = function(methodName, method) {
  // Check if the method name is a string.
  checks.methodName.call(this, methodName);
  // Check if method is a function.
  checks.method.call(this, methodName, method);

  this.schema.methods[methodName] = method;
  this.prototype[methodName] = method;
};

methods.addMethods = function(methods) {
  checks.methods.call(this, methods);

  _.each(methods, function(method, methodName) {
    this.addMethod(methodName, method);
  }, this);
};

methodsOnInitClass = function(schemaDefinition) {
  var Class = this;

  _.extend(Class, methods);

  // Add the "methods" attribute to the schema.
  Class.schema.methods = {};

  if (_.has(schemaDefinition, 'methods')) {
    Class.addMethods(schemaDefinition.methods);
  }
};
```

As you can see, we define bunch of methods that are added to the `Class` by extending it `_.extend(Class, methods);`. Thanks to that we will be able to write `Class.addMethod()`.

What does the `addMethod` function do? It adds the given method to the class's prototype (`this.prototype[methodName] = method;`) and to the schema (`this.schema.methods[methodName] = method;`). And that's everything it does.

We define our module in the separate file.

```js
Astro.createModule({
  name: 'methods',
  init: function() {
    // Method being called on module initialization.
  },
  events: {
    initclass: methodsOnInitClass
  }
});
```

We have to name the module. In our example it's `methods`.

We can define two events in the module definition. They are:

- `initclass`
- `initinstance`

Each event is executed in a different context. The invocation context is related with the name of a method.

- `initclass` - `this` points to the the class
- `initinstance` - `this` points to the class's instance (document being created)

The best way to learn how to write own modules is investigating existing modules.

# Modules list

## Validators

A detailed information about module can be found on [this Wiki page](https://github.com/jagi/meteor-astronomy/wiki/Validators).

## Simple validators

A detailed information about module can be found on [this Wiki page](https://github.com/jagi/meteor-astronomy/wiki/Simple-Validators).

## Behaviors

A detailed information about module can be found on [this Wiki page](https://github.com/jagi/meteor-astronomy/wiki/Behaviors).

## Relations

A detailed information about module can be found on [this Wiki page](https://github.com/jagi/meteor-astronomy/wiki/Relations).

## Query builder

A detailed information about module can be found on [this Wiki page](https://github.com/jagi/meteor-astronomy/wiki/Query-Builder).
