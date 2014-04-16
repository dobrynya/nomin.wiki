Frequently properties being mapped to each other are represented with values of incompatible types. So we need a way to explicitly define conversion rules.

One of the most common cases is conversion between String and Date values. Nomin provides the solution with predefined the dateFormat conversion which receives a pattern to apply as the only parameter.

```groovy
a.strDate = b.details.birth
dateFormat "dd-MM-yyyy"
```

There is another useful conversion named **simple** conversion. It's applicable when we have a limited set of values of the first property corresponding to another set of values of the opposite property. For example, in our case there are boolean value on one side and Gender value on another. So Gender.MALE corresponds **true** value and Gender.FEMALE corresponds to **false**. The next snippet shows how one could define such conversion.

```groovy
a.gender = b.details.sex
simple ([Gender.MALE, true], [Gender.FEMALE, false])

a.stringProperty = b.stringProperty // properties may be instances of the same type
simple (["A1", "B1"], ["A2", "B2"])
```

Note, since Nomin 1.1.1 there is overloaded simple method to be more clearer.

```groovy
a.gender = b.details.sex
simple ([a: Gender.MALE, b: true], [a: Gender.FEMALE, b: false])
```

I think you got the idea :) Please don't confuse the order of elements in pairs, first value is from side a and b is the next.

But it's not all what Nomin provides to you. You are able to define custom conversions using [Groovy closures](http://groovy.codehaus.org/Closures). It's amazing and very powerful feature. You can do anything you desire. No need to create classes, implement interfaces. You place the code performing conversion right there where it's applied.

As the only parameter a closure gets a value that should be converted to an appropriate value for the target property. Let's rewrite the previous conversion using closures.