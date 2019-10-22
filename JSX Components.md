_Documentary_ lets users define their custom components in the `.documentary` folder both in the project directory and the user's home directory (`{project}/.documentary/index.jsx` and `~/.documentary/index.jsx` will be imported). The components are written using _JSX_ syntax and exported as named functions from `jsx` files. The properties the component receives are extracted from the markdown syntax and passed to the hyperscript constructor (from _Preact_).

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Async Components](#async-components)
- [Built-In Components](#built-in-components)
  * [`<`shell command?=""`>`](#shell-command)
  * [`<`argufy`>`](#argufy)
  * [`<`md2html`>`](#md2html)
  * [`<`java`>`](#java)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

For example, the user can define their own component in the following way:

```jsx
import read from '@wrote/read'

/**
 * Display the sponsor information.
 */
export const Sponsor = ({
  name, link, image, children,
}) => {
  return <table>
  <tr/>
  <tr>
    <td align="center">
      <a href={link}>
        <img src={image} alt={name}/>
      </a><br/>
      Sponsored by <a href={link}>{name}</a>.
    </td>
  </tr>
  {children && <tr><td>{children}</td></tr>}
</table>
}

/**
 * The async component to print the source of the document.
 */
export const Source = async ({ src }) => {
  const res = await read(src)
  const e = src.split('.')
  const ext = e[e.length - 1]
  return `\`\`\`${ext}
${res}
\`\`\``
}
```

And then invoke it in the documentation:

```html
<Sponsor name="Tech Nation Visa Sucks"
         link="https://www.technation.sucks"
         image="sponsor.gif">
Get In Touch To Support Documentary
</Sponsor>
```

The result will be rendered HTML:

<table>
  <tr></tr>
  <tr>
    <td align="center">
      <a href="https://www.technation.sucks">
        <img src="https://raw.githubusercontent.com/artdecoweb/www.technation.sucks/master/anim.gif"
          alt="Tech Nation Visa Sucks">
      </a>
      <br>
      Sponsored by 
      <a href="https://www.technation.sucks">Tech Nation Visa Sucks</a>
      .
    </td>
  </tr>
  <tr><td>
  Get In Touch To Support Documentary

  </td>
  </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Async Components

The components can be rendered asynchronously when the component returns a promise. _Documentary_ will wait for the promise to resolve before attempting to render JSX into HTML. Only the root component can be asynchronous, and if it uses other components in its JSX, they must be synchronous.

```js
<Source src="src/index.js" />
```

If a component returns just a string without actually using JSX, then it is pasted into the code as is, see the `Source` example.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

<h2>Web Components</h2>

To receive access to the autosuggestions powered by _VSCode's_ `customData` implementation of web-components.json standard, documentation files need to be written in HTML file format, and the `.vscode/settings.json` has to be updated to include the `html.experimental.customData` property as shown below:

```json5
{
  "html.experimental.customData": [
    "./node_modules/documentary/web-components.json"
  ]
}
```

Then, _Documentary_'s components will be available when pressing CMD + SPACE in the editor.

```html
<shell command="echo" language="fs">
  HELLO WORLD!
  EXAMPLE !@£
</shell>
```

```console
user:~$ echo "HELLO WORLD!" "EXAMPLE !@£"
```

```fs
HELLO WORLD! EXAMPLE !@£
```


<a href="shell.gif" title="Open GIF">
  [[language.png|alt=The Shell Component Autosuggestions In Documentary|width=400]]
<br>Open Gif
</a>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## Built-In Components

There are a number of built-in components at the moment.

### `<`shell command?=""`>`

Either uses `spawn` to spawn a command and pass arguments to it, or `exec` to get the result of a more complex operations such as piping to other commands reachable from shell.

Usage:

```jsx
<shell command="echo"/>
<shell command="echo">ABC</shell>
<shell command="echo">
  Hello World
  example123
</shell>

<shell>
  (echo abc; sleep 1; echo def; sleep 1; echo ghi) | node consume2.js
</shell>
<shell noTrim>
  (echo abc;) | node consume2.js
</shell>
```

Executes a command as if by the user from the terminal, i.e., `$ echo example` and shows its output after printing the command like

````sh
```{language}
$ {command}
```
```{language = sh}
{output}
```
````

__<a name="type-shellprops">`ShellProps`</a>__: Options for the Shell component. TODO: pass options.

|   Name    |       Type       |                                                                                                Description                                                                                                | Default |
| --------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| command   | <em>string</em>  | The command to execute using the `child_process`. If the command is not passed, the children will be used to pass to `exec`, e.g., `(echo abc; sleep 1; echo def; sleep 1; echo ghi) \| node consume.js`. | -       |
| language  | <em>string</em>  | The markdown language of the output.                                                                                                                                                                      | `sh`    |
| err       | <em>boolean</em> | Whether to print STDERR instead of STDOUT (todo: make print both).                                                                                                                                        | `false` |
| children  | <em>string</em>  | The arguments to the program each on new line.                                                                                                                                                            | -       |
| noTrim    | <em>boolean</em> | Whether to disable trim before printing the output.                                                                                                                                                       | `false` |
| noconsole | <em>boolean</em> | Do not print the console block.                                                                                                                                                                           | `false` |

If the command is not passed, the children will be read and executed by the `child_process`._exec_ method. For example, with the following simple receiver:

```js
process.stdin.on('data', d => console.log(`${d}`))
```

The _shell_ component can be used to print output of a complex unix expression. The output will be trimmed before inserting in the documentation. This can be disabled with the `noTrim` option.

```html
<shell>
  (echo abc; sleep 1; echo def; sleep 1; echo ghi) | node test/fixture/node
</shell>
```

<table>
<tr><th>Result Embedded Into README</th></tr>
<tr/>
<tr><td>

```console
user:~$ (echo abc; sleep 1; echo def; sleep 1; echo ghi) | node test/fixture/node
```

```sh
abc

def

ghi
```
</th></td>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/4.svg|width=20]]
</a></p>

### `<`argufy`>`

This component is used together with _Argufy_ package which keeps arguments to command-line programs in an XML file, and allows to generate JS to extract them from `process.argv` easily and in _Google Closure Compiler_-compatible way. _Documentary_ allows to place the table with all arguments defined in the `arguments.xml` file by using `<argufy>types/arguments.xml</argufy>` marker. It's child is the location of the arguments file, and if not given, it will default to `types/arguments.xml`. If an `arg` element had `toc` property, it will also be liked to the ToC using a toc-title. [See the table](#cli) generated for _Documentary_ for an example of how the documentation of CLI arguments will look like.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/5.svg|width=20]]
</a></p>

### `<`md2html`>`

Converts the markdown with `_`/`__`/`*`/`**`/<code>`</code>/
`[link](#link)` into HTML. The main use of this widget is to be able to write tables with markdown and avoid having a whitespace at the bottom of the table row:

```html
<table>
<tr><td>

  `Hello World`: _notice_ the padding at the **bottom** of this row.
</td></tr>
<tr><td>
<md2html>

  `Markdown 2 HTML`: _the text_ has been updated with the **md2html** component.
</md2html>
</td></tr>
</table>
```

<table>
<tr><td>

  `Hello World`: _notice_ the padding at the **bottom** of this row.
</td></tr>
<tr><td>
<code>Markdown 2 HTML</code>: <em>the text</em> has been updated with the <strong>md2html</strong> component.
</td></tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/6.svg|width=20]]
</a></p>

### `<`java`>`

The _Java_ component allow to execute a Java process. The `jar` argument will set the `-jar` option, and all found arguments in the inner code block will be split by whitespace and passed to the process. The cache will be formed based on all arguments that can be resolved to paths on the filesystem, so that the program won't have to be rerun when nothing had changed.

__<a name="type-javaprops">`JavaProps`</a>__: Options for Java.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">jar</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The JAR file to execute.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">lang</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>sh</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The markdown language of the output.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">stderr</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to print STDERR instead of STDOUT.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">children</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The arguments to the program, separated by whitespace. <code>--arg "one arg"</code> not currently supported.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">notrim</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to disable trim before printing the output.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">console</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Print the console block (with user name set to the value of this property) before the result block in form of

```console
console-name:~$ java -jar lib.jar --arg1 --argN data
```
  </td>
 </tr>
</table>

When printing a shell command using console, new lines will be wrapped at `DOCUMENTARY_MAX_COLUMNS` env variable, which is set to _90_ by default. This can be changed to a lesser value when compiling Wiki documentation, for example.

```html
<java jar="path-to-jar.jar" console="doc-wiki" lang="css">
  --argument optionsA --pretty-print
</java>
```

<table>
<tr><th>Java Result</th></tr>
<tr/>
<tr><td>

```console
doc-wiki:~$ java -jar closure-stylesheets.jar --pretty-print \
> example/example.css
```

```css
.left_hand_nav {
  position: absolute;
  width: 180px;
  padding: 3px;
}
.content {
  position: absolute;
  margin-left: 186px;
}
```
</th></td>
</table>

