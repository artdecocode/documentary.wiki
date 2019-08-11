With _Typal_, a package that facilitates management of types in external files, methods are defined using XML schema. _Documentary_ works together with _Typal_ to embed the descriptions of methods into the documentation.

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [`<typedef>` Component For README](#typedef-component-for-readme)
  * [`async runSoftware(path, config=): string`](#async-runsoftwarepath-stringconfig-_namespaceconfig-string)
    * [`_namespace.Config`](#type-_namespaceconfig)
  * [Flags](#flags)
- [Source Code](#source-code)
- [Designs](#designs)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## `<typedef>` Component For README

Keeping types in a separate file not only allows to embed them into documentation, but also into the source code using _Typal's_ **template** feature. This is needed when packages are compiled using _Closure Compiler_, and the _JSDoc_ annotations are lost after compilation. Using the templates and information about methods, it becomes possible to restore editor run-time JSDoc for package consumers.

_For example, a method can be defined in the following way:_

```xml
<types ns="_namespace">
  <method async name="runSoftware" return="string">
    <arg string name="path">The path to the file.</arg>
    <arg opt type="_namespace.Config" name="config">
      The configuration object.
    </arg>
    This function will run the software, and return results.
  </method>

  <type name="Config" desc="The config for the program.">
    <prop name="View" type="Container">
      The view component connected to the store.
    </prop>
    <prop name="actions" type="Object">
      Possible actions for the reducer.
    </prop>
    <prop boolean name="static" opt>
      Whether to render the page as HTML file.
    </prop>
    <fn name="render" return="string">
      <arg name="component" type="Container">
        The JSX component to render.
      </arg>
      The renderning function.
    </fn>
  </type>
</types>
```

_And it can be placed into the source code using the `<typedef>` component:_

```xml
<typedef narrow level="3">wiki/Typal-Methods/api.xml</typedef>
```

The types found inside of the XML file(s) will be linked across the full compiled documentation, either a single README file, or multiple Wiki pages.

<table><tr><th>Example Of Method Embed</th></tr>
<tr><td>

### <code>async <ins>runSoftware</ins>(</code><sub><br/>&nbsp;&nbsp;`path: string,`<br/>&nbsp;&nbsp;`config=: _namespace.Config,`<br/></sub><code>): <i>string</i></code>
This function will run the software, and return results.

 - <kbd><strong>path*</strong></kbd> <em>`string`</em>: The path to the file.
 - <kbd>config</kbd> <em><code><a href="#type-_namespaceconfig" title="The config for the program.">_namespace.Config</a></code></em> (optional): The configuration object.


<strong><a name="type-_namespaceconfig">`_namespace.Config`</a></strong>: The config for the program.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>View*</strong></td>
  <td><em>Container</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The view component connected to the store.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>actions*</strong></td>
  <td><em>Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Possible actions for the reducer.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">static</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to render the page as HTML file.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>render*</strong></td>
  <td><em>(component: Container) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The renderning function.<br/>
   <kbd><strong>component*</strong></kbd> <em><code>Container</code></em>: The JSX component to render.
  </td>
 </tr>
</table>

</tr></td></table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg|width=25]]
</a></p>

### Flags

There are some properties that can be passed to the `typedef` component:

- <kbd>noArgTypesInToc</kbd>: Don't print types of arguments in the table of contents.
- <kbd>slimFunctions</kbd>: Don't print arguments' description and types in the types' tables.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## Source Code

The same type can be placed into the source code by creating a [template](wiki/Typal-Methods/template.js).

<table>
<tr><td>The template uses the <code>@methodType</code> marker to indicate the type of the method.</td></tr>
<tr><td>

```js
const _runSoftware = require('./depack')

/**
 * @methodType {_namespace.runSoftware}
 */
function runSoftware() {

}
```
</td></tr>
<tr><td><em>Typal</em> then parses the types file, and updates the template to place annotations into the compiled file.
Command used: <code>typal template.js -T output.js -t api.xml</code>.
</td></tr>
<tr><td>

```js
const _runSoftware = require('./depack')

/**
 * This function will run the software, and return results.
 * @param {string} path The path to the file.
 * @param {_namespace.Config=} [config] The configuration object.
 * @return {Promise<string>}
 */
function runSoftware() {

}
```
</td></tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## Designs

To provide custom designs of headings for methods, follow [[this guide|Custom-Methods]].

> TODO: implement custom designs of descriptions and tables.



