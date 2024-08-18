This section will explain why we need custom methods and show you how to create custom serializer and deserializer methods for specific types of objects. We will use the `MethodBase` class from the `djangocms_plugie.methods.method_base` module to create the custom methods. Finally, we will show you how to configure Plugie to use the custom methods.

## Introduction
Django CMS plugins are not serializable by default. This is because they are not simple data structures, but complex objects that contain references to other objects. This makes it difficult to serialize them into a JSON format that can be stored in a database or sent over the network.

Django offers a serialization framework that allows you to serialize complex objects into a selectable format (xml, json, yaml). However, the task is not straightforward and requires some additional problem-solving. For instance, if you have a model that uses multi-table inheritance, you will need to decide how to handle the dependencies. 

This makes it complex to have a generic serializer that can handle all cases. In this section, we will show you how to create custom serializer and deserializer methods for specific types of objects. We will use the `MethodBase` class from the `djangocms_plugie.methods.method_base` module to create the custom methods.

## The `MethodBase` Class

The `MethodBase` class is a base class for creating custom serializer and deserializer methods. It provides a set of methods that can be overridden to customize the serialization and deserialization process. The class has the following methods and properties:

- `serialize`: This method is called to serialize an object into a JSON format.
- `deserialize`: This method is called to deserialize a JSON object into an object.
- `type_names`: This property is a list of type names that the method can serialize and deserialize.

### `MethodBase.serialize` Method

The `serialize` method is called to serialize an object into a JSON format. The method takes an object as an argument and returns a JSON object. The method should return a JSON object that represents the object in a format that can be stored in a database or sent over the network, and that will have the complete information needed to deserialize the object.

The `serialize` return object should contain:
- a `_type` meta field that specifies the type of the object. This name should match the name of the model that the object represents, and be included in the `type_names` property of the class.
- zero, one or many data fields that contains the data needed to deserialize the object.

### `MethodBase.deserialize` Method

The `deserialize` method is called to deserialize a JSON object into a python object. The method takes kwargs as an argument, obtained from the JSON object (with the exception of the `_type` field). The method should return an object that represents the expected object type.

### `MethodBase.type_names` Property

The `type_names` property is a list of type names that the method can serialize and deserialize. This property should be overridden in the subclass to specify the type names that the method can handle. The type names should match the names of the models that the method can serialize and deserialize.

## Example: `Datetime`

In this example, we will create a custom serializer and deserializer method for the `datetime` class. We will create a `DateTimeSerializer` class that extends the `MethodBase` class and overrides the `serialize`, `deserialize` methods.

The `DateTimeSerializer` class will serialize a `datetime` object into a JSON object that contains the timestamp. The class will also deserialize a JSON object into a `datetime` object.

```python
from datetime import datetime
from djangocms_plugin.methods.method_base import MethodBase

class DateTimeSerializer(MethodBase):
    type_names = ['datetime']

    @staticmethod
    def serialize(obj):
        return {
        '_type': 'datetime',
        '_timestamp': int(obj.timestamp())
    }

    @staticmethod
    def deserialize(**kwargs):
        timestamp = kwargs.get('_timestamp', None)
        if timestamp is None:
            raise ValueError('Missing _timestamp field')
        return datetime.fromtimestamp(timestamp)
```

Luckily, Plugie provides some default methods for serializing and deserializing common types. You can see the full list of available methods in the [Default Methods](https://github.com/Formlabs/djangocms_plugie/wiki/Default-Methods).

## Setting Up the Custom Serializer-Deserializer Methods

Plugie allows you to create a `custom_methods` folder where you can place your custom serializer-deserializer methods. The methods should be placed in a file with any name, as long as it is a valid Python module name. The methods should be defined as classes that extend the `MethodBase` class and override the `serialize`, `deserialize`, and `type_names` methods.

You can use [Plugie CLI](https://github.com/Formlabs/djangocms_plugie/wiki/Plugie-CLI) command to create the `custom_methods` folder and copy the default methods. This will allow Plugie to work 'out-of-the-box' with most plugins that come with Django CMS. The command is as follows:

```bash
plugie <project_dir>
```

where `<project_dir>` is the directory where the project is located.

This command also creates a `plugie_config.json` file in the project directory, which contains the configuration settings for the project. You can use this file to specify the path to the `custom_methods` folder.

```json
{
    ...
    "custom_methods_path": "plugie/custom_methods"
}
```

Check out the [Plugie CLI](https://github.com/Formlabs/djangocms_plugie/wiki/Plugie-CLI) documentation for more information about the CLI and [plugie_config.json](https://github.com/Formlabs/djangocms_plugie/wiki/plugie_config.json) documentation for more information about the configuration file.