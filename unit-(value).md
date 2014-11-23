#### Description

> In the area of mathematical logic and computer science known as type theory, a unit type is a type that allows only one value (and thus can hold no information). The carrier (underlying set) associated with a unit type can be any singleton set. There is an isomorphism between any two such sets, so it is customary to talk about the unit type and ignore the details of its value. One may also regard the unit type as the type of 0-tuples, i.e. the product of no types.

In English, it's `void`, except it's a real value and can be returned from a function.

#### Namespace

`LanguageExt.Prelude`

#### Example

```C#

    Unit SaveFile(string path, byte[] data)
    {
        File.WriteAllBytes(path,data);
        return unit;
    }

    var unitValue = SaveFile(path, data);
```
#### Remarks

http://en.wikipedia.org/wiki/Unit_type
