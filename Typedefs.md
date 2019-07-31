[_Typal_](https://artdecocode.com/typal/) is a package to manage JSDoc typedefs from a separate `types.xml` file (or files). They can then be placed into JavaScript, used to generate _Google Closure Compiler_ externs and embedded into documentation with _Documentary_. When placed in JS, one of the advantages is that it allows to expand function parameters' properties, so that they are better visible from the IDE:

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [README placement](#readme-placement)
  * [`SetHeaders`](#type-setheaders)
  * [`RightsConfig`](#type-rightsconfig)
  * [`StaticConfig`](#type-staticconfig)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

[[typedef-config.gif|alt=Preview Of The Configure Function]]

The main use of _Typal_ is together with _Documentary_ to insert tables with types' descriptions.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## README placement

To place a type definition as a table into a `README` file, the `TYPEDEF` marker can be used, where the first argument is the path to the `xml` file containing definitions, and the second one is the name of the type to embed. Moreover, links to the type descriptions will be created in the table of contents using the [[TOC Titles|Tables-Of-Contents#toc-titles]], but to prevent this, the `noToc` attribute should be set for a type.

<details>
<summary>Show Types.Xml</summary>

```xml
<types>
  <import name="ServerResponse" from="http"
    link="https://nodejs.org/api/http.html#http_class_http_serverresponse"
  />
  <type name="SetHeaders"
    type="(res: ServerResponse) => any"
    desc="Function to set custom headers on response." />
  <type name="RightsConfig"
    type="{ location: string, rights: number }[]"
    desc="Configuration of read and write access rights." />
  <type name="StaticConfig" desc="Options to setup `koa-static`.">
    <prop string name="root">
      Root directory string.
    </prop>
    <prop number name="maxage" default="0">
      Browser cache max-age in milliseconds.
    </prop>
    <prop boolean name="hidden" default="false">
      Allow transfer of hidden files.
    </prop>
    <prop string name="index" default="index.html">
      Default file name.
    </prop>
    <prop opt type="SetHeaders" name="setHeaders">
      Function to set custom headers on response.
    </prop>
    <prop opt type="Promise.<RightsConfig>" name="rightsPromise">
      The promise which will be resolved with access rights to files.
    </prop>
  </type>
</types>
```
</details>

```
%TYPEDEF path/definitions.xml [TypeName]%
```

For example, using the previously defined `StaticConfig` type from `types/static.xml` file, _Documentary_ will process the following markers:

```
%TYPEDEF types/static.xml ServerResponse%
%TYPEDEF types/static.xml SetHeaders%
%TYPEDEF types/static.xml StaticConfig%
```

or a single marker to include all types in order in which they appear in the `xml` file:

```
%TYPEDEF types/static.xml%
```

and embed resulting type definitions (with the imported type linked to the _Node.JS_ documentation due to its `link` attribute):

[`import('http').ServerResponse`](https://nodejs.org/api/http.html#http_class_http_serverresponse) __<a name="type-httpserverresponse">`http.ServerResponse`</a>__: A writable stream that communicates data to the client. The second argument of the http.Server.on("request") event.

`(res: ServerResponse) => any` __<a name="type-setheaders">`SetHeaders`</a>__: Function to set custom headers on response.

<code>{ location: string, rights: number }</code> __<a name="type-rightsconfig">`RightsConfig`</a>__: Configuration of read and write access rights.

__<a name="type-staticconfig">`StaticConfig`</a>__: Options to setup `koa-static`.

|     Name      |                                                             Type                                                             |                           Description                           |   Default    |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------------ |
| __root*__     | <em>string</em>                                                                                                              | Root directory string.                                          | -            |
| maxage        | <em>number</em>                                                                                                              | Browser cache max-age in milliseconds.                          | `0`          |
| hidden        | <em>boolean</em>                                                                                                             | Allow transfer of hidden files.                                 | `false`      |
| index         | <em>string</em>                                                                                                              | Default file name.                                              | `index.html` |
| setHeaders    | <em><a href="#type-setheaders" title="Function to set custom headers on response.">SetHeaders</a></em>                       | Function to set custom headers on response.                     | -            |
| rightsPromise | <em>Promise&lt;<a href="#type-rightsconfig" title="Configuration of read and write access rights.">RightsConfig</a>&gt;</em> | The promise which will be resolved with access rights to files. | -            |

_Documentary_ wil scan each source file of the documentation first to build a map of all types. Whenever a property appears to be of a known type, it will be automatically linked to the location where it was defined. It is also true for properties described as generic types, such as `Promise<Type>`. This makes it possible to define all types in one place, and then reference them in the API documentation. For the full list of supported types for linking, see [_Typal_'s documentation](https://github.com/artdecocode/typal/#markdown-documentation).

[Read More](doc/typal.md) about types in _Documentary_ including advanced usage with the spread option.