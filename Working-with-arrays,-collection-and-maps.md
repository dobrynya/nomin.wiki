Mapping arrays, collections and maps is either easy as mapping ordinal properties. Elements of the collections will be converted according to the type of the target collection. Collections should be the same arity.

```groovy
a.children = b.details.kids      // List<Child> <-> Set<Kid>
a.options = b.details.properties // Map<String, Object> <-> Map<Integer, Object>
```

We can access elements of a array/collection/map defining an index/key in square braces. When a Collection/Set is accessed by index the required element is retrieve using collection's iterator.

```groovy
a.children[0] = b.details.favoriteKid
a.educationName = b.details.educations[0].name
a.educationDescription = b.details.educations[0].description

// the same approach is applicable to Maps
a.options["birthdate"] = b.details.birth
a.options["name"] = b.name
a.options["lastName"] = b.lastName
```