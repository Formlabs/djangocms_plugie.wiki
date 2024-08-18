Besides the [Default Methods](https://github.com/Formlabs/djangocms_plugie/wiki/Default-Methods), Plugie also includes some built-in methods for serializing and deserializing indispensable types in Django. Differently from the default methods, these methods are not to be overridden but to be used as they are.

## Types
The types that have built-in methods are:
- `relatedmanager`: a manager that allows you to retrieve related objects of any type in a one-to-many relationship
- `manyrelatedmanager`: a manager that allows you to retrieve related objects of any type in a many-to-many relationship
- `list`: a list of objects of any type
- `dict`: a dictionary of objects of any type

Note that all the above types contain objects of other types. Therefore, they recursively serialize and deserialize their contents, including any [custom method](https://github.com/Formlabs/djangocms_plugie/wiki/Add-Custom-Serializer%E2%80%90Deserializer-Methods) that you might add. 