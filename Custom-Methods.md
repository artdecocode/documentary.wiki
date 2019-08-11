Custom method titles can be implemented by providing a `method` JSX component. The component can be placed in the project's directory e.g.,

- `package/.documentary/index.jsx`, or
- `package/.documentary.jsx`

The JSX file read by documentary must export the **named** `method` export:
<table>
<tr/>
<tr><td>

```js
/**
 * A method title for Documentary.
 * @param {Object} opts
 * @param {import('typal/types').Method} opts.method
 */
export const method = ({ method, level }) => {
  const hash = '#'.repeat(level)
  const args = method.args.map(({ name, optional }) => {
    return optional ? `[${name}]` : name
  }).join(', ')
  return `${hash} ${method.name} (${args})`
}
```
</td></tr>
</table>

The component itself, like other [[Documentary Components|JSX Components]] can return a string, a JSX element, or an array of those.

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Method Title Rule](#method-title-rule)
  * [`async runSoftware(path: string, config: Config): string`](#async-runsoftwarepath-stringconfig-view-containeractions-objectstatic-boolean--truerender-function-string)
- [Method Interface](#method-interface)
- [TOC](#toc)
- [Debugging](#debugging)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Method Title Rule

The [[method title rule|Method Titles]] allows to define a method in Markdown using JSON notation using an array of arguments and their types, for example:

````json
```### async runSoftware => string
[
  ["path", "string"],
  ["config", {
    "View": ["Container"],
    "actions": ["object"],
    "static=": ["boolean", true],
    "render=": ["function"]
  }, "Config"]
]
```
````

The method title above would be rendered in the following way:

### <code>async <ins>runSoftware</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string,`<br/>&nbsp;&nbsp;`config: {`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`View: Container,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`actions: object,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`static?: boolean = true,`<br/>&nbsp;&nbsp;&nbsp;&nbsp;`render?: function,`<br/>&nbsp;&nbsp;`},`<br/></sub><code>): <i>string</i></code>

However, it is understandable that developers would want to implement their own designs of method titles, yet use the simplicity and standardisation of notation to their advantage.

In a more [[advanced use case|typal-methods]], methods are defined in a separate file, and can also be embedded into documentation. This page shows how to render the headings of methods and their titles, regardless of where the information about the method comes from.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Method Interface

A method is a special case of a _Typal's_ type and includes the following properties that can be used when rendering the title:

- <kbd>name</kbd>: The name of the method.
- <kbd>async</kbd>: Whether the method is async.
- <kbd>return</kbd>: The return type.
- <kbd>args</kbd>: And the array of arguments.

Each argument is a record of the following type:

- <kbd>name</kbd>: The name of the argument.
- <kbd>type</kbd>: The argument's type. Either a string, or an object as discussed on the [[Method Titles]] page.
- <kbd>optional</kbd>: Whether the argument is optional. This is deduced from arguments' name ending with the `=` symbol.
- <kbd>shortType</kbd>: When an argument is defined as an object as in the example above, this can be used as a shorted title, for example for the table of contents.


<table>
<tr><td>
When the correct JSDoc specifying <code>import('typal/types').Method</code> as the <code>method</code> param is written for the custom component, all this information will be available in the IDE (<em>VSCode</em>):
</td></tr>
<tr><td>

[[desc.png|alt=VSCode autocompletion hints]]
</table>

Finally, the component will receive the `level` property indicating the level at which the heading should be placed.

Therefore, by following the custom implementation provided at the top of the page, the following result will be achieved:

```markdown
## Table Of Contents

- [Table Of Contents](#table-of-contents)
- [runSoftware (path, [config])](#runsoftware-path-config)

## runSoftware (path, [config])
```

<details><summary>Show Source</summary>

````markdown
## Table Of Contents

%TOC%

```## async runSoftware => string
[
  ["path", "string"],
  ["config=", {
    "View": ["Container"],
    "actions": ["object"],
    "static?": ["boolean", true],
    "render?": ["function"]
  }, "Config"]
]
```
````
</details>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## TOC

After the method title is placed, another pass will generate tables of contents at the end by looking for `#{...}` and `<h{1-6}>` headings. To supply a custom link for the table of contents, it's possible to call the `documentary.addDToc` method:

```js
/**
 * A method title for Documentary.
 * @param {Object} opts
 * @param {import('typal/types').Method} opts.method
 * @param {import('documentary')} opts.documentary
 */
export const method = ({ method, level, documentary }) => {
  const hash = '#'.repeat(level)
  const args = method.args.map(({ name, optional }) => {
    return optional ? `[${name}]` : name
  }).join(', ')

  const sig = `${hash} ${method.name} (${args})`

  /* can use Documentary engine to generate TOC entry
  const dtoc = documentary.addDtoc('MT', {
    args: method.args.map(({ name, type, shortType, optional }) => {
      const N = `${name}${optional ? '=' : ''}`
      return [N, type, shortType]
    }),
    hash,
    isAsync: method.async,
    name: method.name,
    returnType: method.return,
    replacedTitle: sig,
    noArgTypesInToc,
  }) */

  const dtoc = documentary.addDtoc('MT', {
    string: `${method.name}()`,
    replacedTitle: sig,
    level,
  })

  return `${dtoc}${sig}`
}
```

There are two possibilities to use the `addDToc` method: either to use _Documentary_'s engine to render the heading for the link, using information about the method, or to give the string that should appear in TOC. When giving a string, 3 options are expected:

- <kbd>string</kbd>: The string to display in TOC.
- <kbd>replacedTitle</kbd>: The title that will serve as heading. It will be used to generate a link in the same format that [_GitHub_ uses](https://github.com/jch/html-pipeline/blob/master/lib/html/pipeline/toc_filter.rb), so that's basically the return of the component.
- <kbd>level</kbd>: Controls the level of TOC where to place the link.

The updated generated documentation looks the following:

```markdown
## Table Of Contents

- [Table Of Contents](#table-of-contents)
- [runSoftware()](#runsoftware-path-config)

## runSoftware (path, [config])
```

Notice how this time, because the `string` was passed with the title without arguments, they don't appear in the table of contents, yet are present in the heading and participate in the formation of the link.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## Debugging

To debug a method title, the following configuration can be created for _VS Code_:

```json
{
  "type": "node",
  "request": "launch",
  "name": "Launch Doc",
  "program": "${workspaceFolder}/node_modules/.bin/doc",
  "env": { "NODE_DEBUG": "doc" },
  "skipFiles": [
    "<node_internals>/**/*.js"
  ]
}
```

Then either a breakpoint should be set in the component's file, or the `debugger` statement added somewhere in the code. Without any arguments, _Documentary_ will read the `documentary` source directory and produce output to _STDOUT_. No JSX setup is required since _Documentary_ uses _ÀLaMode_ internally for transpilation.





