FlatBuffers provide a custom schema language which allows us to specialise the types and the structure of the data we intend to store and read. For an in-depth understanding of schema definition language please visit FlatBuffers official website <https://google.github.io/flatbuffers/flatbuffers_guide_writing_schema.html>

For the sake of this article I would like to start with a very simple schema:

```
table Person {
  name: string;
  age : int;
}

root_type Person;
```

This schema enable us to do following in Swift:

```swift
let person = Person(name: "maxim", age: 34)
person.toByteArray 
// [12, 0, 0, 0, 8, 0, 12, 0, 4, 0, 8, 0, 8, 0, 0, 0, 8, 0, 0, 0, 34, 0, 0, 0, 5, 0, 0, 0, 109, 97, 120, 105, 109]
```
The result of `person.toByteArray` method call is a 32 byte long array that you can see on the next line. This byte array can be stored to disk or send to another machine. It is basically an equivalent to following JSON object.

```json
{"name":"maxim","age":34}
```

While JSON is designed to be human readable, FlatBuffers is optimised to be machine readable.
To get the name of the person from JSON we would have to write something like:

```swift
let person = try? NSJSONSerialization.JSONObjectWithData(jsonData, options: NSJSONReadingOptions.MutableContainers)
let age = (person as? NSDictionary)["age"] as? NSNumber
```

The method call `NSJSONSerialization.JSONObjectWithData` hides a lot of complexity for us. But in reality, it has to tokenise the string, reproduce the tree structure which the JSON text represents and than transform it into instances of `NSDictionary`, `NSArray`, `NSString` or `NSNumber`. On the second line we have to do a lots of casting because there is no schema and there is no way to know which of the four `NS` classes will be returned.

FlatBuffersSwift can achieve the same goal with following two lines:

```swift
let person = Person.LazyAccess(data: fbData)
let age = person.age
```

The first line will not parse anything, it will just create and return an instance of `Person.LazyAccess` class. The second line will return an Int32 because we defined the `age` property to be an `int` and ints are 32 bits long in FlatBuffers. Will there be some parsing involved on the second line? Nope!

### How does it work?
To understand how FlatBuffers achieve this kind of fast data access we have to analyse the byte array.
