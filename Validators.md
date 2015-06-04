**Table of content**

* [Introduction](#introduction)
* [Installation](#installation)
* [Adding validators](#adding-validators)
  * **[Validators in field definition](#validators-in-field-definition) NEW in 0.10.6**
  * [Reusing validators](#reusing-validators)
  * [Nested validators](#nested-validators)
  * **[Nested fields validation](#nested-fields-validation) NEW in 0.10.0**
  * **[Validation function](#validation-function) NEW in 0.10.0**
  * [Writing validators](#writing-validators)
* [Validation](#validation)
  * [Single field validation](#single-field-validation)
  * **[All fields validation](#single-field-validation) NEW in 0.10.5**
  * [Server validation](#server-validation)
  * **[Validation order](#validation-order) NEW in 0.10.0**
* [Errors](#errors)
  * [Getting errors](#getting-errors)
  * [Creating message](#creating-message)
  * [Displaying errors](#displaying-errors)
* [Validators list](#validators-list)
  * [Type validators](#type-validators)
    * [string](#string)
    * [number](#number)
    * **[boolean](#boolean) NEW in 0.10.1**
    * [array](#array)
    * [object](#object)
    * [date](#date)
    * [email](#email)
  * [Existence validators](#existance-validators)
    * [required](#required)
    * [null](#null)
    * [notNull](#notnull)
    * [has](#has)
  * [Size validators](#size-validators)
    * **[length](#length) NEW in 0.10.0**
    * [minLength](#minlength)
    * [maxLength](#maxlength)
    * [gt](#gt)
    * [gte](#gte)
    * [lt](#lt)
    * [lte](#lte)
  * [Comparison validators](#comparison-validators)
    * [choice](#choice)
    * [unique](#unique)
    * [equal](#equal)
    * [equalTo](#equalto)
    * [regexp](#regexp)
  * [Logical validators](#logical-validators)
    * [and](#and)
    * [or](#or)

# Introduction

The validators module introduces a nice way of checking fields values' validity. For instance, we can check whether the given field's value is an email string or matches a regular expression. You can also write your own validators. You can add it to your Meteor project using the following command.

# Installation

```sh
$ meteor add jagi:astronomy-validators
```

# Adding validators

Let's see how to add validators to our model.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: Validators.minLength(5, 'At least 5 character!')
  }
});
```

As you can see, we've added `minLength` validator to the `title` field. We just pass an object of key - value pairs, where key is the field name and value is validation function. The `minLength` is one of many predefined validation functions. You can also create your own functions. In the next section of this document you will find list of all validators.

The validation function takes two arguments, both are optional. The first one is the option(s) that given validator may need to work. It can be array, string, number, boolean or any object. It depends on the validator's type. The second argument is a custom error message. You can skip that one if you want to display default message.

We also have several ways of adding validators to already defined schema.

```js
Post.addValidator('email', Validators.email());

Post.addValidators({
  title: Validators.string(),
  email: Validators.email()
});
```

Sometimes writing such long names of validators may be frustrating. To avoid that we suggest creating shorter alias for the `Validators` variable.

```js
// Local (in given file) alias.
var v = Validators;
Post.addValidators({
  title: v.string(),
  email: v.email()
});

// Self executing function returning all validators object.
Post.addValidators((function(v) {
  return {
    title: v.string(),
    email: v.email()
  };
}(Validators)));
```

Each field can have multiple validators assigned to it. In this case instead passing a single validation function we pass an array of validation functions.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: [
      Validators.required(),
      Validators.string(),
      Validators.minLength(5, 'At least 5 character!')
    ]
  }
});
```

## Validators in field definition

If you want to keep your validators next to the fields definition, to make it organized better, you can add validators like in the example below.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: {
    'title': {
      type: 'string',
      validators: [
        Validators.required(),
        Validators.string(),
        Validators.minLength(5)
      ]
    }
  }
});
```

Now, you can clearly see what validators are apply to the field just by looking at the definition of the field.

## Reusing validators

It may happen that you will repeat certain validation rules over and over again. With validators for Astronomy it's fairly simple to reuse validators. Let's take a look at the example.

```js
var reqStrMin5 = [
  Validators.required(),
  Validators.string(),
  Validators.minLength(5)
];

Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: reqStrMin5,
    name: reqStrMin5
  }
});
```

You can also use this group of validators in a different class. Moreover you use a group of validators as a nested validator in a different validation rule.

```js
var reqStr = [
  Validators.required(),
  Validators.string()
];

Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: Validators.or(
      Validators.null(),
      Validators.and(reqStr)
    ),
    name: reqStr
  }
});
```

You can use many different combinations.

## Nested validators

Array of validators, in the example above, acts as `and` operator. Every validator from the array has to pass validation for the field to be valid. One more time, let's take a look at the example.

```js
Post.addValidator('title', [
  Validators.string(),
  Validators.minLength(5)
]);
```

Instead passing an array we can use the `and` validator, as shown below.

```js
Post.addValidator('title', Validators.and([
  Validators.string(),
  Validators.minLength(5)
]));
```

Of course, it's longer form than using just an array, but it can be handy in other situations. Let's say we want the title field to be a string with the min length of 5 characters but it can also be empty. The rule for such situation would be: `null || (string && minLength(5))`. Let's see how to crete a validator for such rule.

```js
Post.addValidator('title', Validators.or([
  Validators.null(),
  Validators.and([
    Validators.string(),
    Validators.minLength(5)
  ])
]));
```

## Nested fields validation

There are situation when you want to validate fields that are nested in an array or object. We can do this validation thanks to nested validators. Let's take a look at the example.

```js
User = Astro.Class({
  name: 'User',
  collection: Users,
  fields: {
    firstName: 'string',
    object: 'object',
    addresses: {
      type: 'array',
      default: []
    }
  },
  validators: {
    'object.property': [
      Validators.required(),
      Validators.string()
    ],
    'addresses': [
      Validators.required(),
      Validators.array(),
      Validators.minLength(1, 'Provide at least one address')
    ],
    'addresses.$': [
      Validators.object(),
      Validators.has('city'),
      Validators.has('state')
    ],
    'addresses.$.city': [
      Validators.required(),
      Validators.string(),
      Validators.minLength(2)
    ],
    'addresses.$.state': [
      Validators.required(),
      Validators.string(),
      Validators.length(2)
    ],
    'addresses.0.state': [
      Validators.equal('CA')
    ]
  }
});
```

As you can see instead of passing field name, we pass list of fields separated with "." like the following `object.property`. If the nested field is an array we use the `array.$` pattern. If we want to validate object's property in the array we use `array.$.objectProperty` pattern. If we want to validate property of the object under particular array index we use the `array.3.objectProperty` pattern.

## Validation function

You can also pass custom validation function, but you lose a little bit of validators functionality. You can't pass validation params and all the validation depends on you. When field's value passed a validation then you have to return `true` and `false` otherwise.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: function(fieldValue, fieldName) {
      return fieldsName.length > 5;
    }
  }
});
```

## Writing validators

We will describe process of creating validator on the example of the `maxLength` validator. There is a whole code of this validator in the listing below.

```js
Astro.createValidator({
  name: 'maxLength',
  validate: function(fieldValue, fieldName, maxLength) {
    if (!fieldValue) {
      return false;
    }

    return fieldValue.length <= maxLength;
  },
  events: {
    validationerror: function(e) {
      var fieldName = e.data.field;
      var maxLength = e.data.options;

      e.data.message = 'The "' + fieldName +
        '" field\'s value length has to be at most ' + maxLength;
    }
  }
});
```

We have two mandatory attributes. The first one is the `name` attribute. Under this name the validator will be added to the global `Validators` object. We can also assign a returned value from the `Validator` function to our custom variable and use it as an alias.

```js
validator = Astro.createValidator({
  name: 'validatorName',
  validate: function(fieldValue, fieldName, options) {
    /* ... */
  },
  events: {
    validationerror: function(e) {
      // Set error message for validator.
      e.data.message = 'Error message';
      /* ... */
    }
  }
});
```

The second mandatory attribute is the `validate` function. It should return a boolean value indicating if given field passed validation. The `validate` function receives three arguments: field's value, option(s) and name. The options argument can be for instance the number with which we are comparing current field's value. In the example of the `maxLength` validator, the options argument is `maxLength` of the string.

There is also an optional attribute which is the events object with the definition of the `validationerror` event. The `validationerror` event receives event object as the first argument. We can set the `e.data.message` attribute's value to set an error message for validator. The error message can be overridden by other `validationerror` events defined on the level of class or in the global scope.

# Validation

To validate an object against defined validation rules, we have to call the `validate` function on the given object. It returns `true` if object passed all validation and `false` otherwise.

```js
var post = new Post();
if (post.validate()) {
  post.save();
}
```

## Single field validation

We can also validate a single field or a single validation pattern by passing the field name or the validation pattern as the first parameter of the `validate` function.

```js
// Validate field.
var post = new Post();
if (post.validate('title')) {
  post.save();
}
```

```js
// Validate pattern.
var user = new User();
if (user.validate('addresses.$.state')) {
  user.save();
}
```

## All fields validation

The `validate` function stops execution after the first invalid field / invalid validation pattern. However, there are situation when you would like to execute all validators and collect all the errors. There is the `validateAll` function for that.

```js
var post = new Post();
if (post.validateAll()) {
  user.save();
}
```

## Server validation

Let's say we want to perform some validation on the server to be sure that data is not corrupt. The example of such validation may be uniqueness of the email address in the collection of users.

Here is the class definition:

```js
User = Astro.Class({
  name: 'User',
  collection: Users,
  fields: {
    email: 'string'
  },
  validators: {
    email: [
      Validators.required(),
      Validators.unique(),
      Validators.email()
    ]
  }
});
```

In the `Form` template's event handler after clicking the save button, we call `/user/save` method and pass the `user` object. In the callback function as the first argument we get an error object that we can use to populate our user object with errors using the `catchValidationException` function.

```js
Template.Form.events({
  'click [name=save]': function(e, tmpl) {
    var user = this;

    Meteor.call('/user/save', user, function(err) {
      if (err) {
        user.catchValidationException(err);
      }
    });
  }
});
```

The `/user/save` method looks like in the listing below. When there are any validation errors we have to throw them using the `throwValidationException` function.

```js
Meteor.methods({
  '/user/save': function(user) {
    if (user.validate()) {
      user.save();
      return user;
    }

    user.throwValidationException();
  }
});
```

## Validation order

Let's say we've added multiple validators using different methods. We also have validators in parent classes and we are not satisfied with the order validation takes place. We can change the validation order by passing the `validationOrder` property to the class schema. The validation order property is an array or fields (or patterns) in which validation should take place. Let's take a look at the example below.

```js
User = Astro.Class({
  name: 'User',
  collection: Users,
  fields: {
    firstName: 'string',
    lastName: 'string',
    email: 'string',
    age: 'number'
  },
  validators: {
    firstName: Validators.minLength(3),
    lastName: Validators.minLength(3),
    email: Validators.email(),
    age: Validators.gt(18)
  },
  validationOrder: [
    'age',
    'email',
    'lastName',
    'firstName'
  ]
});
```

As you can see, we reversed validation. We can also reverse validation in already existing class.

```js
User.setValidationOrder(['email', 'lastName', 'age', 'firstName']);
```

# Errors

## Getting errors

At the root of validation system is the possiblity of getting error message for fields that didn't pass validation. We can get an error message for a particular field using the `getValidationError` function or we can just take all validation errors using `getValidationErrors` method. Both methods returns a reactive data.

```js
var post = new Post();
if (post.validate()) {
  post.save();
} else {
  console.log(post.getValidationError('title')); // Get error message (if present) for `title` field.

  // Or.

  console.log(post.getValidationErrors()); // Get all error messages.
}
```

Another very important thing is possibility to check whether there are any errors. We can check if there are any errors or if the given field has a validation error. For that purpose we have two function `hasValidationErrors` and `hasValidationError`. Both methods are the reactive data sources.

```js
var post = new Post();
post.validate();

if (post.hasValidationErrors()) {
  alert(post.getValidationError('title')); // Get error message for `title` field.
}

if (post.hasValidationError('title')) {
  alert(post.getValidationError('title')); // Get error message for `title` field.
}
```

## Creating message

In case of a validation error, we have to generate an error message. The error message generation consists of few steps which we will discuss in the moment. We can leave this process to the validator. However if we want something more than a standard error message, then we should consider hooking into that process.

The validation error can be generated in the one of few steps.

- Custom validation error message/function passed as a second argument of the validator
- The `validationerror` event triggered on the object
- The global `validationerror` event
- Default validator's error message
- Standard validation error message

We can hook into three first steps.

The first one you already got familiar with. Take an example.

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: Validators.minLength(5, 'Custom error message')
  }
});
```

The second one is more flexible...

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: Validators.minLength(5)
  },
  events: {
    validationerror: function(e) {
      var messages = {
        title: 'Not correct title!'
      };

      e.data.message = messages[e.data.field];
    }
  }
});
```

... or something like...

```js
Post = Astro.Class({
  name: 'Post',
  collection: Posts,
  fields: ['title'],
  validators: {
    title: Validators.minLength(5)
  },
  events: {
    validationerror: function(e) {
      var messages = {
        minLength: 'Too short!'
      };

      e.data.message = messages[e.data.validator];
    }
  }
});
```

The third step is the global `validationerror` event which can override the process of an error message generation.

```js
Astro.eventManager.on('validationerror', function(e) {
  var messages = {
    minLength: 'Too short!'
  };

  e.data.message = messages[e.data.validator];
});
```

As you can see we can compose an error message based on many rules that are passed to the event. The event object contains `data` attribute which stores few valuable attributes:

- `data.field` - a name of the field
- `data.value` - a value of the field
- `data.validator` - a name of the validator
- `data.options` - options passed to the validation in the class schema definition
- `data.message` - a validation message that you have to set

Thanks to that flexibility, we can create an error messages that fits our needs. We can for instance internationalize the error messages or create some dictionary of error messages - there are no limitations.

## Displaying errors

To display errors in templates you can use all three mentioned above methods: `getValidationError`, `hasValidationErrors` and `hasValidationError`. You can use them as normal methods in the templates.

```hbs
{{#with post}}
<input type="text" name="title" />
<div class="error">{{getValidationError "title"}}</div>
{{/with}}
```

Sometimes we display a `div` element with an error message that has some styling and we wouldn't want this element to be visible until validation happens and there are any errors. In this case, we can use the `hasValidationErrors` method that is a reactive data source.

```hbs
<input type="text" name="title" />
{{#if post.hasValidationErrors}}<div class="error">{{post.getValidationError "title"}}</div>{{/if}}
```

Or when we want to check presence of the validation error only for the particular field.

```hbs
<input type="text" name="title" />
{{#if post.hasValidationError "title"}}<div class="error">{{post.getValidationError "title"}}</div>{{/if}}
```

# Validators list

## Type validators

### string

The `string` validator doesn't take any options as the first argument and it's function is to check whether the field's value is a string.

```js
Post.addValidator('title', Validators.string());
```

### number

The `number` validator doesn't take any options as the first argument and it's function is to check whether the field's value is a number.

```js
Post.addValidator('commentsCount', Validators.number());
```

### boolean

The `boolean` validator doesn't take any options as the first argument and it's function is to check whether the field's value is a boolean.

```js
Post.addValidator('commentsCount', Validators.boolean());
```


### array

The `array` validator doesn't take any options as the first argument and it's function is to check whether the field's value is an array.

```js
Post.addValidator('commentsCount', Validators.array());
```

### object

The `object` validator doesn't take any options as the first argument and it's function is to check whether the field's value is an object.

```js
Post.addValidator('commentsCount', Validators.object());
```

### date

The `date` validator doesn't take any options as the first argument and it's function is to check whether the field's value is a date.

```js
Post.addValidator('createdAt', Validators.date());
```

### email

The `email` validator doesn't take any options as the first argument and it's function is to check whether the field's value is a valid e-mail address.

```js
Post.addValidator('createdAt', Validators.email());
```

## Existence validators

### required

The `required` validator doesn't take any options as the first argument and it's function is to check whether the field's value had been set to any value.

```js
Post.addValidator('title', Validators.required());
```

### null

The `null` validator doesn't take any options as the first argument and it's function is to check whether the field's value is null.

```js
Post.addValidator('title', Validators.null());
```

### notNull

The `notNull` validator doesn't take any options as the first argument and it's function is to check whether the field's value is not null.

```js
Post.addValidator('title', Validators.notNull());
```

### has

The `has` validator takes as the first argument a property name. Its function is to check whether the field's value, which should be an object, has given property.

```js
Post.addValidator('object', Validators.has('propertyName'));
```

## Size validators

### length

The `length` validator takes a number as the first argument and it's function is to check whether the field's value is exactly X characters long. Where X is the first argument of the validator. It can also works on fields of `Array` type, then it checks number of elements in the array.

```js
Post.addValidator('title', Validators.length(5));
```

### minLength

The `minLength` validator takes a number as the first argument and it's function is to check whether the field's value is at least X characters long. Where X is the first argument of the validator. It can also works on fields of `Array` type, then it checks number of elements in the array.

```js
Post.addValidator('title', Validators.minLength(5));
```

### maxLength

The `maxLength` validator takes a number as the first argument and it's function is to check whether the field's value is at most X characters long. Where X is the first argument of the validator. It can also works on fields of `Array` type, then it checks number of elements in the array.

```js
Post.addValidator('title', Validators.maxLength(10));
```

### gt

The `gt` validator takes as the first argument a number, a date or any other value that can be compared. Its function is to check whether the field's value is greater than one provided as the argument. It can also take a function as the argument, then it will be executed first and returned value will be used in the comparison.

```js
Post.addValidator('commentsCount', Validators.gt(10));
// In this example we are checking whether end date is greater than beginning
// date that is stored in the same object. As you can see, `this` points to the
// object on which validation takes place.
Post.addValidator('endDate', Validators.gt(function() {
  return this.begDate;
});
```

### gte

The `gte` validator takes as the first argument a number, a date or any other value that can be compared. Its function is to check whether the field's value is greater or equal to the one provided as the argument. It can also take a function as the argument, then it will be executed first and returned value will be used in the comparison.

```js
Post.addValidator('commentsCount', Validators.gte(10));
// In this example we are checking whether end date is greater than on equal to
// beginning date that is stored in the same object. As you can see, `this`
// points to the object on which validation takes place.
Post.addValidator('endDate', Validators.gte(function() {
  return this.begDate;
});
```

### lt

The `lt` validator takes as the first argument a number, a date or any other value that can be compared. Its function is to check whether the field's value is less than one provided as the argument. It can also take a function as the argument, then it will be executed first and returned value will be used in the comparison.

```js
Post.addValidator('commentsCount', Validators.lt(10));
// In this example we are checking whether end date is less than beginning
// date that is stored in the same object. As you can see, `this` points to the
// object on which validation takes place.
Post.addValidator('endDate', Validators.lt(function() {
  return this.begDate;
});
```

### lte

The `lte` validator takes as the first argument a number, a date or any other value that can be compared. Its function is to check whether the field's value is less or equal to the one provided as the argument. It can also take a function as the argument, then it will be executed first and returned value will be used in the comparison.

```js
Post.addValidator('commentsCount', Validators.lte(10));
// In this example we are checking whether end date is less than on equal to
// beginning date that is stored in the same object. As you can see, `this`
// points to the object on which validation takes place.
Post.addValidator('endDate', Validators.lte(function() {
  return this.begDate;
});
```

## Comparison validators

### choice

The `choice` validator checks whether the field's value is equal to one of the values provided as the first argument of the validator.

```js
Post.addValidator('sex', Validators.choice(['male', 'female']));
```

### unique

The `unique` validator checks whether the field's value is unique.

```js
// Each email address has to be unique.
Post.addValidator('email', Validators.unique());
```

### equal

The `equal` validator checks whether the field's value is equal to the value of the first argument passed to the validator. It can also take a function as the argument, then it will be executed first and returned value will be used in the comparison.

```js
Post.addValidator('title', Validators.equal('test'));
```

### equalTo

The `equalTo` validator checks whether the field's value is equal to value of the field which name was passed to the validator as the first argument.

```js
Post.addValidator('pass1', Validators.equalTo('pass2'));
```

### regExp

The `regExp` validator checks whether the field's value matches the regular expression pattern that was passed to the validator as the first argument.

```js
Post.addValidator('title', Validators.regExp(/^[a-zA-Z0-9]+$/));
```

## Logical validators

### and

The `and` validator takes sub validators list as a param and checks if all validators passed validation.

```js
Post.addValidator('title', Validators.and([
  Validators.string(),
  Validators.minLength(5)
]));
```

### and

The `or` validator takes sub validators list as a param and checks if any of the validators from the list passed validation.

```js
Post.addValidator('title', Validators.or([
  Validators.null(),
  Validators.string()
]));
```