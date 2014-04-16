# Exceptions while using automapping
If automapping is used while mapping two objects be aware that any other hint or mapping rule will be ignored as long as nomin is able to find both sides with the same name.

So for example:
```groovy
mappingFor a: SideA, b: SideB
automap()

a.status = b.status
```

Any mapping rule for the property status will be ignored. 

You have 2 choices here:
* have different property names on each side so automapping will not be used in this case
* do not use automapping and use your wished conversion