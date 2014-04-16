Mapping rules are defined as usual assignments, but they actually work in both directions.

Mapping affectors/specificators, if exist, should follow the mapping rule they affect. Affectors specifies details of data transferring such as conversions, type hints, using different mapping cases. This will be covered in the rest of the documentation.

Do not forget to define mapping sides, classes to be mapped to each other. Let's start.

```groovy
mappingFor a: Person, b: Employee // this defines mapping sides
a.name = b.name
a.lastName = b.last

a.birthDate = b.details.birth // we go deep through the object tree not limited with one level

a = b.details // propagating the state of a instance to b.details and vice versa
```

Does Nomin have the ability to use some static value instead of value of a property? Of course!

```groovy
a.version = 1
a.message = "Just some message"

b.parsingDate = new Date()
b.mappedBy = "Nomin"
```