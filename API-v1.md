<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
### TOC

- [Classes](#classes)
- [Constants](#constants)
- [Typedefs](#typedefs)
- [LogWrapper](#logwrapper)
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
- [DEPENDENCY_TYPE_OPTIONAL : <code>string</code>](#dependency_type_optional--codestringcode)
- [DEPENDENCY_TYPE_PEER : <code>string</code>](#dependency_type_peer--codestringcode)
- [Options : <code>object</code>](#options--codeobjectcode)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Classes

<dl>
<dt><a href="#LogWrapper">LogWrapper</a></dt>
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
<dt><a href="#DEPENDENCY_TYPE_OPTIONAL">DEPENDENCY_TYPE_OPTIONAL</a> : <code>string</code></dt>
<dd><p>The optional dependency type: &#39;optional&#39;.</p>
</dd>
<dt><a href="#DEPENDENCY_TYPE_PEER">DEPENDENCY_TYPE_PEER</a> : <code>string</code></dt>
<dd><p>The peer dependency type: &#39;peer&#39;.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Options">Options</a> : <code>object</code></dt>
<dd></dd>
</dl>

<a name="LogWrapper"></a>

## LogWrapper
Class which defines a `logger` wrapper usable in this module.
       <p>
       **NOTE:** This class is not to be intended to be called from
       outside this module!

**Kind**: global class  

* [LogWrapper](#LogWrapper)
    * [new LogWrapper([logger])](#new_LogWrapper_new)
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
    * [.write(md, options)](#MdWriter+write) ⇒ <code>bluebird</code> &#124; <code>exports</code> &#124; <code>module.exports</code>

<a name="new_MdWriter_new"></a>

### new MdWriter()
Constructs the writer.

**Returns**: <code>[MdWriter](#MdWriter)</code> - - The instance.  
<a name="MdWriter+write"></a>

### mdWriter.write(md, options) ⇒ <code>bluebird</code> &#124; <code>exports</code> &#124; <code>module.exports</code>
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
    * [.nl([amount])](#Md+nl) ⇒ <code>[Md](#Md)</code>
    * [.end([amount])](#Md+end) ⇒ <code>\*</code>

<a name="new_Md_new"></a>

### new Md(pkg, options, logger)
Constructs the Markdown string from given package object.

**Returns**: <code>[Md](#Md)</code> - - The instance.  

| Param | Type | Description |
| --- | --- | --- |
| pkg | <code>object</code> | - |
| options | <code>object</code> | - |
| logger | <code>logger</code> | - |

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

<a name="Md+nl"></a>

### md.nl([amount]) ⇒ <code>[Md](#Md)</code>
Adds newlines of the given `amount`.

**Kind**: instance method of <code>[Md](#Md)</code>  
**Returns**: <code>[Md](#Md)</code> - - This instance for concatenated calls.  
**Access:** public  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [amount] | <code>number</code> | <code>2</code> | The amount of newlines to add. |

<a name="Md+end"></a>

### md.end([amount]) ⇒ <code>\*</code>
Returns the Markdown string (optionally adds newlines).

**Kind**: instance method of <code>[Md](#Md)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [amount] | <code>number</code> | The final amount of newlines. |

<a name="PkgReader"></a>

## PkgReader
Class which reads an validates (by JSON schema) a _package.json_ file.

**Kind**: global class  

* [PkgReader](#PkgReader)
    * [new PkgReader()](#new_PkgReader_new)
    * [.read(options)](#PkgReader+read) ⇒ <code>Promise.&lt;T&gt;</code>

<a name="new_PkgReader_new"></a>

### new PkgReader()
Constructs the constants.

**Returns**: <code>[PkgReader](#PkgReader)</code> - - The instance.  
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

