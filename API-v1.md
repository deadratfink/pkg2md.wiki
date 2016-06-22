<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
### TOC

- [Modules](#modules)
- [Classes](#classes)
- [Constants](#constants)
- [Functions](#functions)
- [Typedefs](#typedefs)
- [pkg2md](#pkg2md)
- [~~LogWrapper~~](#logwrapper)
- [MdWriter](#mdwriter)
- [Md](#md)
- [PkgReader](#pkgreader)
- [PkgToMd](#pkgtomd)
- [UTF8 : <code>string</code>](#utf8--codestringcode)
- [DEFAULT_MD_FILE : <code>string</code>](#default_md_file--codestringcode)
- [DEFAULT_PKG_FILE : <code>string</code>](#default_pkg_file--codestringcode)
- [DEFAULT_REGISTRY : <code>string</code>](#default_registry--codestringcode)
- [DEPENDENCY_TYPE_PROD : <code>string</code>](#dependency_type_prod--codestringcode)
- [DEPENDENCY_TYPE_DEV : <code>string</code>](#dependency_type_dev--codestringcode)
- [DEPENDENCY_TYPE_BUNDLED : <code>string</code>](#dependency_type_bundled--codestringcode)
- [DEPENDENCY_TYPE_BUNDLE : <code>string</code>](#dependency_type_bundle--codestringcode)
- [DEPENDENCY_TYPE_OPTIONAL : <code>string</code>](#dependency_type_optional--codestringcode)
- [DEPENDENCY_TYPE_PEER : <code>string</code>](#dependency_type_peer--codestringcode)
- [NAME_REG_EXP : <code>RegExp</code>](#name_reg_exp--coderegexpcode)
- [EMAIL_REG_EXP : <code>RegExp</code>](#email_reg_exp--coderegexpcode)
- [URL_REG_EXP : <code>RegExp</code>](#url_reg_exp--coderegexpcode)
- [createHeadlinePrefix(headlineDepth) ⇒ <code>Promise.&lt;string&gt;</code> ℗](#createheadlineprefixheadlinedepth-%E2%87%92-codepromise&ltstring&gtcode-%E2%84%97)
- [personSort(person1, person2) ⇒ <code>number</code> ℗](#personsortperson1-person2-%E2%87%92-codenumbercode-%E2%84%97)
- [loadPackageSchema() ⇒ <code>object</code> ℗](#loadpackageschema-%E2%87%92-codeobjectcode-%E2%84%97)
- [Person : <code>object</code>](#person--codeobjectcode)
- [Options : <code>object</code>](#options--codeobjectcode)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Modules

<dl>
<dt><a href="#module_pkg2md">pkg2md</a></dt>
<dd></dd>
</dl>

## Classes

<dl>
<dt><del><a href="#LogWrapper">LogWrapper</a></del></dt>
<dd><p>Class which defines a <code>logger</code> wrapper usable in this module.
       <p>
       <strong>NOTE:</strong> This class is not to be intended to be called from
       outside this module!</p>
</dd>
<dt><a href="#MdWriter">MdWriter</a></dt>
<dd><p>Class which writes Markdown file.</p>
</dd>
<dt><a href="#Md">Md</a></dt>
<dd><p>Utility class which wraps a Markdown string and provides useful operations on this string.</p>
</dd>
<dt><a href="#PkgReader">PkgReader</a></dt>
<dd><p>Class which reads an validates (by JSON schema) a <em>package.json</em> file.</p>
</dd>
<dt><a href="#PkgToMd">PkgToMd</a></dt>
<dd><p>Class which converts a <em>package.json</em> to a MD file.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#UTF8">UTF8</a> : <code>string</code></dt>
<dd><p>The &#39;utf8&#39; constant.</p>
</dd>
<dt><a href="#DEFAULT_MD_FILE">DEFAULT_MD_FILE</a> : <code>string</code></dt>
<dd><p>The default Markdown file: &#39;README.md&#39;.</p>
</dd>
<dt><a href="#DEFAULT_PKG_FILE">DEFAULT_PKG_FILE</a> : <code>string</code></dt>
<dd><p>The default package file: &#39;package.json&#39;.</p>
</dd>
<dt><a href="#DEFAULT_REGISTRY">DEFAULT_REGISTRY</a> : <code>string</code></dt>
<dd><p>The default registry: &#39;<a href="https://registry.npmjs.org/">https://registry.npmjs.org/</a>&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_PROD">DEPENDENCY_TYPE_PROD</a> : <code>string</code></dt>
<dd><p>The production dependency type: &#39;&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_DEV">DEPENDENCY_TYPE_DEV</a> : <code>string</code></dt>
<dd><p>The development dependency type: &#39;dev&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_BUNDLED">DEPENDENCY_TYPE_BUNDLED</a> : <code>string</code></dt>
<dd><p>The bundled dependency type: &#39;bundled&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_BUNDLE">DEPENDENCY_TYPE_BUNDLE</a> : <code>string</code></dt>
<dd><p>The alternative bundled dependency type: &#39;bundle&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_OPTIONAL">DEPENDENCY_TYPE_OPTIONAL</a> : <code>string</code></dt>
<dd><p>The optional dependency type: &#39;optional&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_PEER">DEPENDENCY_TYPE_PEER</a> : <code>string</code></dt>
<dd><p>The peer dependency type: &#39;peer&#39;.</p>
</dd>
<dt><a href="#NAME_REG_EXP">NAME_REG_EXP</a> : <code>RegExp</code></dt>
<dd><p>A RegExp to parse a name in &quot;flat&quot; person strings, e.g. <code>Barney Rubble</code> in</p>
<pre><code>Barney Rubble &lt;b@rubble.com&gt; (http://barnyrubble.tumblr.com/)
</code></pre></dd>
<dt><a href="#EMAIL_REG_EXP">EMAIL_REG_EXP</a> : <code>RegExp</code></dt>
<dd><p>A RegExp to parse an email in &quot;flat&quot; person strings, e.g. <code>b@rubble.com</code> in</p>
<pre><code>Barney Rubble &lt;b@rubble.com&gt; (http://barnyrubble.tumblr.com/)
</code></pre></dd>
<dt><a href="#URL_REG_EXP">URL_REG_EXP</a> : <code>RegExp</code></dt>
<dd><p>A RegExp to parse a URL in &quot;flat&quot; person strings, e.g.
<code>http://barnyrubble.tumblr.com/</code> in</p>
<pre><code>Barney Rubble &lt;b@rubble.com&gt; (http://barnyrubble.tumblr.com/)
</code></pre></dd>
</dl>

## Functions

<dl>
<dt><a href="#createHeadlinePrefix">createHeadlinePrefix(headlineDepth)</a> ⇒ <code>Promise.&lt;string&gt;</code> ℗</dt>
<dd><p>Creates a headline prefix from given depth number.</p>
</dd>
<dt><a href="#personSort">personSort(person1, person2)</a> ⇒ <code>number</code> ℗</dt>
<dd><p>Does a lower case person name sort.</p>
</dd>
<dt><a href="#loadPackageSchema">loadPackageSchema()</a> ⇒ <code>object</code> ℗</dt>
<dd><p>Loads the schema for <em>package.json</em>.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Person">Person</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Options">Options</a> : <code>object</code></dt>
<dd></dd>
</dl>

<a name="module_pkg2md"></a>

## pkg2md
**License**: MIT  
<a name="LogWrapper"></a>

## ~~LogWrapper~~
***Deprecated***

Class which defines a `logger` wrapper usable in this module.
       <p>
       **NOTE:** This class is not to be intended to be called from
       outside this module!

**Kind**: global class  
**Access:** protected  

* ~~[LogWrapper](#LogWrapper)~~
    * [new LogWrapper([logger])](#new_LogWrapper_new)
    * [.logInstance](#LogWrapper+logInstance) : <code>logger</code> &#124; <code>cli</code> &#124; <code>console</code> ℗
    * [.info(msg)](#LogWrapper+info)
    * [.debug(msg)](#LogWrapper+debug)
    * [.trace(msg)](#LogWrapper+trace)
    * [.error(msg)](#LogWrapper+error)
    * [.verboseOptions(options)](#LogWrapper+verboseOptions) ⇒

<a name="new_LogWrapper_new"></a>

### new LogWrapper([logger])
Constructs the `LogWrapper`.

**Returns**: <code>[LogWrapper](#LogWrapper)</code> - - The instance.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [logger] | <code>logger</code> &#124; <code>cli</code> &#124; <code>console</code> | <code>console</code> | Logger object. |

**Example**  
```js
var logger = ...;
var logWrapper = new LogWrapper(logger);
```
<a name="LogWrapper+logInstance"></a>

### logWrapper.logInstance : <code>logger</code> &#124; <code>cli</code> &#124; <code>console</code> ℗
The logger instance.

**Kind**: instance property of <code>[LogWrapper](#LogWrapper)</code>  
**Access:** private  
<a name="LogWrapper+info"></a>

### logWrapper.info(msg)
Log the options with INFO level.

**Kind**: instance method of <code>[LogWrapper](#LogWrapper)</code>  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The message to log. |

**Example**  
```js
var logger = ...;
var logWrapper = new LogWrapper(logger);
var msg = '...';
logWrapper.info(msg);
```
<a name="LogWrapper+debug"></a>

### logWrapper.debug(msg)
Log the options with DEBUG level (if logger supports it, else with INFO).

**Kind**: instance method of <code>[LogWrapper](#LogWrapper)</code>  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The message to log. |

**Example**  
```js
var logger = ...;
var logWrapper = new LogWrapper(logger);
var msg = '...';
logWrapper.debug(msg);
```
<a name="LogWrapper+trace"></a>

### logWrapper.trace(msg)
Log the options with TRACE level (if logger supports it, else with DEBUG).

**Kind**: instance method of <code>[LogWrapper](#LogWrapper)</code>  
**Access:** public  
**See**: [#debug](#debug)  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The message to log. |

**Example**  
```js
var logger = ...;
var logWrapper = new LogWrapper(logger);
var msg = '...';
logWrapper.trace(msg);
```
<a name="LogWrapper+error"></a>

### logWrapper.error(msg)
Log the options with ERROR level.

**Kind**: instance method of <code>[LogWrapper](#LogWrapper)</code>  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The message to log. |

**Example**  
```js
var logger = ...;
var logWrapper = new LogWrapper(logger);
var msg = '...';
logWrapper.error(msg);
```
<a name="LogWrapper+verboseOptions"></a>

### logWrapper.verboseOptions(options) ⇒
Log the options with INFO level.

**Kind**: instance method of <code>[LogWrapper](#LogWrapper)</code>  
**Returns**: A Promise containing the passed `options` object.  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>[Options](#Options)</code> | The properties to log with INFO. |

**Example**  
```js
var logger = ...;
var logWrapper = new LogWrapper(logger);
var options = {
    ...
};
logWrapper.verboseOptions(options)
    .then(function (options) {
        ...
    });
```
<a name="MdWriter"></a>

## MdWriter
Class which writes Markdown file.

**Kind**: global class  

* [MdWriter](#MdWriter)
    * [new MdWriter()](#new_MdWriter_new)
    * [.writeToFile(md, options, resolve, reject)](#MdWriter+writeToFile) ⇒ <code>Promise.&lt;string&gt;</code> ℗
        * [~mkdirAndWrite()](#MdWriter+writeToFile..mkdirAndWrite) ℗
    * [.write(md, options)](#MdWriter+write) ⇒ <code>Promise.&lt;string&gt;</code>

<a name="new_MdWriter_new"></a>

### new MdWriter()
Constructs the writer.

**Returns**: <code>[MdWriter](#MdWriter)</code> - - The instance.  
<a name="MdWriter+writeToFile"></a>

### mdWriter.writeToFile(md, options, resolve, reject) ⇒ <code>Promise.&lt;string&gt;</code> ℗
Writes a serialized object to file. Forces overwriting the destination file if `options.force` `true`.

**Kind**: instance method of <code>[MdWriter](#MdWriter)</code>  
**Returns**: <code>Promise.&lt;string&gt;</code> - - Containing the write success message to handle by caller (e.g. for logging).  
**Throws**:

- <code>Error</code> - If serialized JSON file could not be written due to any reason.

**Access:** private  

| Param | Type | Description |
| --- | --- | --- |
| md | <code>[Md](#Md)</code> | The object holding markdown to write into file. |
| options | <code>[Options](#Options)</code> | The write options. |
| resolve | <code>function</code> | The Promise `resolve` callback. |
| reject | <code>function</code> | The Promise `reject` callback. |

<a name="MdWriter+writeToFile..mkdirAndWrite"></a>

#### writeToFile~mkdirAndWrite() ℗
Ensures that all dirs exists for dest and writes the file.

**Kind**: inner method of <code>[writeToFile](#MdWriter+writeToFile)</code>  
**Access:** private  
<a name="MdWriter+write"></a>

### mdWriter.write(md, options) ⇒ <code>Promise.&lt;string&gt;</code>
**Kind**: instance method of <code>[MdWriter](#MdWriter)</code>  
**Access:** public  

| Param |
| --- |
| md | 
| options | 

<a name="Md"></a>

## Md
Utility class which wraps a Markdown string and provides useful operations on this string.

**Kind**: global class  

* [Md](#Md)
    * [new Md(pkg, options, logger)](#new_Md_new)
    * [.append(content, [amount])](#Md+append) ⇒ <code>[Md](#Md)</code>
    * [.appendCodeBlock(content, [amount], [language])](#Md+appendCodeBlock) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.nl([amount])](#Md+nl) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.headline(content, headlineDepth)](#Md+headline) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.title()](#Md+title) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.description()](#Md+description) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.parseStringifiedPerson(person)](#Md+parseStringifiedPerson) ⇒ <code>[Promise.&lt;Person&gt;](#Person)</code>
    * [.repository([headline])](#Md+repository) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.staff([headline])](#Md+staff) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.installation([headline])](#Md+installation) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.tests([headline])](#Md+tests) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.dependencies(depType)](#Md+dependencies) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.bin([headline])](#Md+bin) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.main([headline])](#Md+main) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.config([headline])](#Md+config) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.scripts([headline])](#Md+scripts) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.engines([headline])](#Md+engines) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.keywords([headline])](#Md+keywords) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.os([headline])](#Md+os) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.cpu([headline])](#Md+cpu) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.license([headline])](#Md+license) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
    * [.end([amount])](#Md+end) ⇒ <code>string</code>

<a name="new_Md_new"></a>

### new Md(pkg, options, logger)
Constructs the Markdown string from given package object.

**Returns**: <code>[Md](#Md)</code> - - The instance.  

| Param | Type | Description |
| --- | --- | --- |
| pkg | <code>object</code> | The _package.json_ representation as object. |
| options | <code>[Options](#Options)</code> | The |
| logger | <code>logger</code> | The logger to use. |

<a name="Md+append"></a>

### md.append(content, [amount]) ⇒ <code>[Md](#Md)</code>
Appends the given `content` to the Markdown string and adds newlines.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Md](#Md)</code> - - This instance for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>string</code> |  | The content to append. |
| [amount] | <code>number</code> | <code>2</code> | The amount of newlines to add. |

<a name="Md+appendCodeBlock"></a>

### md.appendCodeBlock(content, [amount], [language]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Appends the given `content` to the Markdown string as code block and adds newlines.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - This instance for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>string</code> |  | The content to append as code block. |
| [amount] | <code>number</code> | <code>2</code> | The amount of newlines to add. |
| [language] | <code>string</code> |  | The language of the code. |

<a name="Md+nl"></a>

### md.nl([amount]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Adds newlines of the given `amount`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - This instance for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [amount] | <code>number</code> | <code>2</code> | The amount of newlines to add. |

<a name="Md+headline"></a>

### md.headline(content, headlineDepth) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - This instance for concatenated calls.  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| content | <code>string</code> | The content used as headline. |
| headlineDepth | <code>number</code> | The depth of the headline. |

<a name="Md+title"></a>

### md.title() ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Creates a title for the target document. A title is either applied from:
1. `options.title` (if exists) or
2. `pkg.name` (from _package.json_)
If `pkg.homepage` is set, the title will be turned into a link to its URL
value automatically.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - This instance for concatenated calls.  
**Access:** public  
<a name="Md+description"></a>

### md.description() ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes a description if `options.desc` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - The `Promise` resolving with `this`.  
**Access:** public  
<a name="Md+parseStringifiedPerson"></a>

### md.parseStringifiedPerson(person) ⇒ <code>[Promise.&lt;Person&gt;](#Person)</code>
Parses a "flat" person info string, e.g. which has such a pattern:
```
Barney Rubble <b@rubble.com> (http://barnyrubble.tumblr.com/)
```

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Person&gt;](#Person)</code> - - A Promise resolving the person object.  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| person | <code>string</code> | The person's string to parse. |

<a name="Md+repository"></a>

### md.repository([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the repository section (a table overview about configured repositories).

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - The `Promise` resolving with `this` for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Repository&quot;</code> | The headline for this section. |

<a name="Md+staff"></a>

### md.staff([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the collaborators section (a table overview about configured persons)
including their roles:
1. The author
2. Contributors
3. Maintainers
The first column is the role, the second the name linked by the URL and the last
contains the email link.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - The `Promise` resolving with `this` for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Collaborators&quot;</code> | The headline for this section. |

<a name="Md+installation"></a>

### md.installation([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the installation section.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - The `Promise` resolving with `this` for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Installation&quot;</code> | The headline for this section. |

<a name="Md+tests"></a>

### md.tests([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the tests section.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - The `Promise` resolving with `this` for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Installation&quot;</code> | The headline for this section. |

<a name="Md+dependencies"></a>

### md.dependencies(depType) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the dependencies info for given dependency type if `options.deps` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| depType | <code>string</code> | The type of dependencies. |

<a name="Md+bin"></a>

### md.bin([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the binary mappings if `options.bin` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Binary Mappings&quot;</code> | A headline for the section. |

<a name="Md+main"></a>

### md.main([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the main executable if `options.main` is set to `true`.
Writes the main executable if `options.main` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Main File&quot;</code> | A headline for the section. |

<a name="Md+config"></a>

### md.config([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the NPM configuration mappings if `options.config` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;NPM Configuration&quot;</code> | A headline for the section. |

<a name="Md+scripts"></a>

### md.scripts([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the NPM scripts mappings if `options.scripts` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;NPM Scripts&quot;</code> | A headline for the section. |

<a name="Md+engines"></a>

### md.engines([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the engines info if `options.engines` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Engine Support&quot;</code> | A headline for the section. |

<a name="Md+keywords"></a>

### md.keywords([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the keywords if `options.keywords` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;Keywords&quot;</code> | A headline for the section. |

<a name="Md+os"></a>

### md.os([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the OS support if `options.os` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;OS Support&quot;</code> | A headline for the section. |

<a name="Md+cpu"></a>

### md.cpu([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the CPU support if `options.cpu` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;CPU Support&quot;</code> | A headline for the section. |

<a name="Md+license"></a>

### md.license([headline]) ⇒ <code>[Promise.&lt;Md&gt;](#Md)</code>
Writes the License(s) if `options.lic` is set to `true`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Promise.&lt;Md&gt;](#Md)</code> - - A `Promise` resolving with `this`.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [headline] | <code>string</code> | <code>&quot;License|Licenses&quot;</code> | A headline for the section. |

<a name="Md+end"></a>

### md.end([amount]) ⇒ <code>string</code>
Returns the Markdown string (optionally adds newlines), ususally after creation has finished.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>string</code> - - The Markdown created.  

| Param | Type | Description |
| --- | --- | --- |
| [amount] | <code>number</code> | The final amount of newlines. |

<a name="PkgReader"></a>

## PkgReader
Class which reads an validates (by JSON schema) a _package.json_ file.

**Kind**: global class  

* [PkgReader](#PkgReader)
    * [new PkgReader()](#new_PkgReader_new)
    * [.validate(pkg, options)](#PkgReader+validate) ⇒ <code>Promise</code> ℗
    * [.read(options)](#PkgReader+read) ⇒ <code>Promise.&lt;T&gt;</code>

<a name="new_PkgReader_new"></a>

### new PkgReader()
Constructs the constants.

**Returns**: <code>[PkgReader](#PkgReader)</code> - - The instance.  
<a name="PkgReader+validate"></a>

### pkgReader.validate(pkg, options) ⇒ <code>Promise</code> ℗
If `pkg` is invalid it rejects with a proper validation error, else it
resolves with `pkg` object.

**Kind**: instance method of <code>[PkgReader](#PkgReader)</code>  
**Returns**: <code>Promise</code> - - Resolves with the `pkg` object.  
**Access:** private  

| Param | Type | Description |
| --- | --- | --- |
| pkg | <code>object</code> | The package object to validate. |
| options | <code>object</code> | The validate/read options. |

<a name="PkgReader+read"></a>

### pkgReader.read(options) ⇒ <code>Promise.&lt;T&gt;</code>
**Kind**: instance method of <code>[PkgReader](#PkgReader)</code>  

| Param |
| --- |
| options | 

<a name="PkgToMd"></a>

## PkgToMd
Class which converts a _package.json_ to a MD file.

**Kind**: global class  

* [PkgToMd](#PkgToMd)
    * [new PkgToMd()](#new_PkgToMd_new)
    * [.writeMarkdown(options)](#PkgToMd+writeMarkdown) ⇒ <code>Promise</code>

<a name="new_PkgToMd_new"></a>

### new PkgToMd()
Constructs the ....

**Returns**: <code>[PkgToMd](#PkgToMd)</code> - - The instance.  
<a name="PkgToMd+writeMarkdown"></a>

### pkgToMd.writeMarkdown(options) ⇒ <code>Promise</code>
**Kind**: instance method of <code>[PkgToMd](#PkgToMd)</code>  
**Returns**: <code>Promise</code> - -  

| Param |
| --- |
| options | 

<a name="UTF8"></a>

## UTF8 : <code>string</code>
The 'utf8' constant.

**Kind**: global constant  
**Access:** public  
<a name="DEFAULT_MD_FILE"></a>

## DEFAULT_MD_FILE : <code>string</code>
The default Markdown file: 'README.md'.

**Kind**: global constant  
**Access:** public  
<a name="DEFAULT_PKG_FILE"></a>

## DEFAULT_PKG_FILE : <code>string</code>
The default package file: 'package.json'.

**Kind**: global constant  
**Access:** public  
<a name="DEFAULT_REGISTRY"></a>

## DEFAULT_REGISTRY : <code>string</code>
The default registry: 'https://registry.npmjs.org/'.

**Kind**: global constant  
**Access:** public  
<a name="DEPENDENCY_TYPE_PROD"></a>

## DEPENDENCY_TYPE_PROD : <code>string</code>
The production dependency type: ''.

**Kind**: global constant  
**Access:** public  
<a name="DEPENDENCY_TYPE_DEV"></a>

## DEPENDENCY_TYPE_DEV : <code>string</code>
The development dependency type: 'dev'.

**Kind**: global constant  
**Access:** public  
<a name="DEPENDENCY_TYPE_BUNDLED"></a>

## DEPENDENCY_TYPE_BUNDLED : <code>string</code>
The bundled dependency type: 'bundled'.

**Kind**: global constant  
**Access:** public  
<a name="DEPENDENCY_TYPE_BUNDLE"></a>

## DEPENDENCY_TYPE_BUNDLE : <code>string</code>
The alternative bundled dependency type: 'bundle'.

**Kind**: global constant  
**Access:** public  
<a name="DEPENDENCY_TYPE_OPTIONAL"></a>

## DEPENDENCY_TYPE_OPTIONAL : <code>string</code>
The optional dependency type: 'optional'.

**Kind**: global constant  
**Access:** public  
<a name="DEPENDENCY_TYPE_PEER"></a>

## DEPENDENCY_TYPE_PEER : <code>string</code>
The peer dependency type: 'peer'.

**Kind**: global constant  
**Access:** public  
<a name="NAME_REG_EXP"></a>

## NAME_REG_EXP : <code>RegExp</code>
A RegExp to parse a name in "flat" person strings, e.g. `Barney Rubble` in
```
Barney Rubble <b@rubble.com> (http://barnyrubble.tumblr.com/)
```

**Kind**: global constant  
**Access:** public  
<a name="EMAIL_REG_EXP"></a>

## EMAIL_REG_EXP : <code>RegExp</code>
A RegExp to parse an email in "flat" person strings, e.g. `b@rubble.com` in
```
Barney Rubble <b@rubble.com> (http://barnyrubble.tumblr.com/)
```

**Kind**: global constant  
**Access:** public  
<a name="URL_REG_EXP"></a>

## URL_REG_EXP : <code>RegExp</code>
A RegExp to parse a URL in "flat" person strings, e.g.
`http://barnyrubble.tumblr.com/` in
```
Barney Rubble <b@rubble.com> (http://barnyrubble.tumblr.com/)
```

**Kind**: global constant  
**Access:** public  
<a name="createHeadlinePrefix"></a>

## createHeadlinePrefix(headlineDepth) ⇒ <code>Promise.&lt;string&gt;</code> ℗
Creates a headline prefix from given depth number.

**Kind**: global function  
**Returns**: <code>Promise.&lt;string&gt;</code> - - A Promise resolving the created prefix.  
**Access:** private  

| Param | Type | Description |
| --- | --- | --- |
| headlineDepth | <code>number</code> | The amount of hash-signs forprefix. |

<a name="personSort"></a>

## personSort(person1, person2) ⇒ <code>number</code> ℗
Does a lower case person name sort.

**Kind**: global function  
**Access:** private  

| Param | Type | Description |
| --- | --- | --- |
| person1 | <code>[Person](#Person)</code> &#124; <code>string</code> | The one person to sort against `person2`, if type is `Object` then `person1.name` is used for sorting! |
| person2 | <code>[Person](#Person)</code> &#124; <code>string</code> | The one person to sort against `person1`, if type is `Object` then `person2.name` is used for sorting! |

<a name="loadPackageSchema"></a>

## loadPackageSchema() ⇒ <code>object</code> ℗
Loads the schema for _package.json_.

**Kind**: global function  
**Returns**: <code>object</code> - - The JSON schema.  
**Access:** private  
<a name="Person"></a>

## Person : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The name of the person. |
| email | <code>string</code> | The email of the person. |
| url | <code>string</code> | The URL of the person's page. |

<a name="Options"></a>

## Options : <code>object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| origin | <code>string</code> | <code>&quot;yaml&quot;</code> | The origin type. |
| target | <code>string</code> | <code>&quot;js&quot;</code> | The target type. |
| src | <code>string</code> &#124; <code>Readable</code> &#124; <code>object</code> |  | The source. |
| dest | <code>string</code> &#124; <code>Writable</code> &#124; <code>object</code> |  | The destination. |
| indent | <code>number</code> | <code>4</code> | The indention in files. |
| imports | <code>string</code> |  | The exports name for reading from JS source file or objects only. |
| exports | <code>string</code> |  | The exports name for usage in JS destination files only. |

