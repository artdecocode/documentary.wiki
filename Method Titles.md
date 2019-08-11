_Documentary_ can generate neat titles useful for API documentation. The method signature should be specified in a `JSON` array, where every member is an argument written as an array containing its name and type. The type can be either a string, or an object.

For object types, each value is an array which contains the property type and its default value. To mark a property as optional, the `=` symbol can be used at the end of the key (_Closure Compiler_ convention).

It is possible to supply a [[custom rendering function|Custom Methods]] for method titles, which override the default style, and can specify what title to use in the table of contents.

The last item in the argument array is used when the argument is an object and is a short name to be place in the table of contents (so that a complex object can be referenced to its type).

### <code>async <ins>runSoftware</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string,`<br/>&nbsp;&nbsp;`config: {`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`View: Container,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`actions: object,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`static?: boolean = true,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`render?: function,`<br/>&nbsp;&nbsp;`},`<br/></sub><code>): <i>string</i></code>

Generated from

````m
```### async runSoftware => string
[
  ["path", "string"],
  ["config", {
    "View": ["Container"],
    "actions": ["object"],
    "static?": ["boolean", true],
    "render?": ["function"]
  }, "Config"]
]
```
````

### <code>async <ins>runSoftware</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string,`<br/></sub><code>): <i>void</i></code>

Generated from

````m
```### async runSoftware
[
  ["path", "string"]
]
```
````

### <code><ins>runSoftware</ins>(): <i>string</i></code>

Generated from

````m
```### runSoftware => string
```
````


### <code><ins>runSoftware</ins>(): <i>void</i></code>

Generated from

````m
```### runSoftware
```
````