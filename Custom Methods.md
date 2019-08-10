Custom method titles can be implemented by providing a `method` component. The component can be placed in the project's directory, e.g.,

- `.documentary/index.jsx`, or
- `.documentary.jsx`

And export the named `method` export:
```js
/**
 * A method title for Documentary.
 * @param {Object} opts
 * @param {import('typal/types').Method} opts.method
 */
export const method = ({ method }) => {
  const args = method.args.map(({ name, optional }) => {
    return optional ? `[${name}]` : name
  }).join(', ')
  return `## ${method.name} (${args})`
}
```

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Method Title Rule](#method-title-rule)
  * [`async runSoftware(path: string, config: Config): string`](#async-runsoftwarepath-stringconfig-view-containeractions-objectstatic-boolean--truerender-function-string)
- [Typal Methods](#typal-methods)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Method Title Rule

The [[method title rule|Method Titles]] allows to define a method in Markdown using JSON notation using an array of arguments and their types, for example:

````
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

The method title above would be rendered in the following way:

### <code>async <ins>runSoftware</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string,`<br/>&nbsp;&nbsp;`config: {`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`View: Container,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`actions: object,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`static?: boolean = true,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`render?: function,`<br/>&nbsp;&nbsp;`},`<br/></sub><code>): <i>string</i></code>

However, it is understandable that developers would want to implement their own designs of method titles, yet use the simplicity of notation to their advantage. In more [advanced used case](#typal-methods), the methods are defined in a separate file, and can also be embedded into documentation.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Typal Methods

With _Typal_, a package that allows to keep types in a separate file, methods are defined using XML schema. This not only allows to embed them into documentation, but also into the source code using the template feature. This is needed when packages are compiled using _Closure Compiler_, and the _JSDoc_ annotations are lost after compilation. Using the templates and information about methods, it becomes possible to restore editor run-time JSDoc for package consumers.

_For example, a method can be defined in the following way:_

```xml
<types>
  <method async name="runSoftware" return="string">
    <arg string name="path">The path to the file.</arg>
    <arg type="Config" name="config">The configuration object.</arg>
  </method>
</types>
```

_And it can be placed into the source code:_

<typedef narrow>wiki/Custom Methods/api.xml</typedef>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>



