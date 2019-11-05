> Note: SetJsonProperty has been designed to work with **Azure DevOps** pipelines running specifically on **Windows** machines.
  
## Set your property path

This couldn't be easier, simply specify the property path as you would in javascript.  

```json
{
    "MyProperty":"TheValueToUpdate"
}
```

To target the above property `MyProperty` and update it's value, you would set `MyProperty` as your Property Path.
  
### Nested objects

```json
{
    "Property1": "Value1",
    "MyNestedObject": {
        "MyProperty": "TheValueToUpdate"
    }
}
```

In the above example, you would target `MyProperty` the same as you would in javascript `MyNestedObject.MyProperty` You don't have to stop there, you can access properties on objects nested much deeper than that.
  
### Nested objects and arrays

```json
{
    "Property1": "Value1",
    "MyNestedObject": {
        "NestedProperty": [
            {
                "Key": "Value1"
            },
            {
                "Key": "Value2"
            },
            {
                "Key": "Value3"
            }
        ]
    }
}
```

In the above example, let's say you wanted to target the second instance of `Key` and update it's value. Again, as with javascript, you would specify the property path and an array index like so `MyNestedObject.NestedProperty[1].Key`

## Providing a new value

There are a number of ways you can provide a value with which to update your property. You can simply enter a value into the "Property Value" field e.g. `MyNewValue`. You can specify an environment variable too, for example your build number `$(Build.BuildNumber)`  
  
This means you can also access an environment variable that has been set by another task, previously in your pipeline.  

> **Note:** When your json data is saved back to file, it will be uglified (no white space).