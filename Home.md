
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#375EAB">

  <title>myjson - The Go Programming Language</title>

<link type="text/css" rel="stylesheet" href="/lib/godoc/style.css">

<link rel="stylesheet" href="/lib/godoc/jquery.treeview.css">
<script type="text/javascript">window.initFuncs = [];</script>
</head>
<body>

<div id='lowframe' style="position: fixed; bottom: 0; left: 0; height: 0; width: 100%; border-top: thin solid grey; background-color: white; overflow: auto;">
...
</div><!-- #lowframe -->

<div id="topbar" class="wide"><div class="container">
<div class="top-heading" id="heading-wide"><a href="/">The Go Programming Language</a></div>
<div class="top-heading" id="heading-narrow"><a href="/">Go</a></div>
<a href="#" id="menu-button"><span id="menu-button-arrow">&#9661;</span></a>
<form method="GET" action="/search">
<div id="menu">
<a href="/doc/">Documents</a>
<a href="/pkg/">Packages</a>
<a href="/project/">The Project</a>
<a href="/help/">Help</a>

<a href="/blog/">Blog</a>


<a id="playgroundButton" href="http://play.golang.org/" title="Show Go Playground">Play</a>

<span class="search-box"><input type="search" id="search" name="q" placeholder="Search" aria-label="Search" required><button type="submit"><span><!-- magnifying glass: --><svg width="24" height="24" viewBox="0 0 24 24"><title>submit search</title><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/><path d="M0 0h24v24H0z" fill="none"/></svg></span></button></span>
</div>
</form>

</div></div>


<div id="playground" class="play">
	<div class="input"><textarea class="code" spellcheck="false">package main

import "fmt"

func main() {
	fmt.Println("Hello, 世界")
}</textarea></div>
	<div class="output"></div>
	<div class="buttons">
		<a class="run" title="Run this code [shift-enter]">Run</a>
		<a class="fmt" title="Format this code">Format</a>
		
		<a class="share" title="Share this code">Share</a>
		
	</div>
</div>


<div id="page" class="wide">
<div class="container">


  <h1>
    Package myjson
    <span class="text-muted"></span>
  </h1>







<div id="nav"></div>


<!--
	Copyright 2009 The Go Authors. All rights reserved.
	Use of this source code is governed by a BSD-style
	license that can be found in the LICENSE file.
-->
<!--
	Note: Static (i.e., not template-generated) href and id
	attributes start with "pkg-" to make it impossible for
	them to conflict with generated attributes (some of which
	correspond to Go identifiers).
-->

	<script type='text/javascript'>
	document.ANALYSIS_DATA = null;
	document.CALLGRAPH = null;
	</script>

	
		
		<div id="short-nav">
			<dl>
			<dd><code>import "github.com/GuoYuefei/myjson/src/myjson"</code></dd>
			</dl>
			<dl>
			<dd><a href="#pkg-overview" class="overviewLink">Overview</a></dd>
			<dd><a href="#pkg-index" class="indexLink">Index</a></dd>
			
				<dd><a href="#pkg-examples" class="examplesLink">Examples</a></dd>
			
			
			</dl>
		</div>
		<!-- The package's Name is printed as title by the top-level template -->
		<div id="pkg-overview" class="toggleVisible">
			<div class="collapsed">
				<h2 class="toggleButton" title="Click to show Overview section">Overview ▹</h2>
			</div>
			<div class="expanded">
				<h2 class="toggleButton" title="Click to hide Overview section">Overview ▾</h2>
				<p>
*
</p>
<pre>Copyright 2018 The Go Authors Solomon Guo. All rights reserved.
</pre>
<p>
​	Use of this source code is governed by a LGPL-style
​	license that can be found in the LICENSE file.
</p>
<p>
---------------------------------------------------------------
</p>
<pre>Myjson is a parsing library for json,
And other libraries with the same features are not used, purely original.
The author may use fewer standard libraries and never rely on the third library.
If you find a code leak, you can like to make an issue, or directly propose a solution. thank you all.
</pre>

			</div>
		</div>
		<div id="example_" class="toggle">
	<div class="collapsed">
		<p class="exampleHeading toggleButton">▹ <span class="text">Example</span></p>
	</div>
	<div class="expanded">
		<p class="exampleHeading toggleButton">▾ <span class="text">Example</span></p>
		
		
		
			<p>Code:</p>
			<pre class="code">file, _ := os.Open(&#34;yy.json&#34;)
jso, err := GetJsObjectByReader(file)

if err != nil {
    <span class="comment">//do something</span>
}

v := GetFromJsObject(jso, &#34;date.time.hour&#34;)
fmt.Print(v.GetAsIntIgnore())

<span class="comment">//or</span>

bs, _ := ioutil.ReadFile(&#34;yy.json&#34;)
v = Get(bs, &#34;date.time.minutes&#34;)
fmt.Println(&#34; :&#34;, v.GetAsIntIgnore())

<span class="comment"></pre>
			
			<p>Output:</p>
			<pre class="output">14 : 26
</pre>
			
		
	</div>
</div>


		<div id="pkg-index" class="toggleVisible">
		<div class="collapsed">
			<h2 class="toggleButton" title="Click to show Index section">Index ▹</h2>
		</div>
		<div class="expanded">
			<h2 class="toggleButton" title="Click to hide Index section">Index ▾</h2>

		<!-- Table of contents for API; must be named manual-nav to turn off auto nav. -->
			<div id="manual-nav">
			<dl>
			
				<dd><a href="#pkg-constants">Constants</a></dd>
			
			
			
				
				<dd><a href="#CompressJson">func CompressJson(bs []byte) []byte</a></dd>
			
			
				
				<dd><a href="#JsObject">type JsObject</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#GetJsObject">func GetJsObject(json []byte) (JsObject, error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#GetJsObjectByBufReader">func GetJsObjectByBufReader(reader *bufio.Reader) (JsObject, error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#GetJsObjectByReader">func GetJsObjectByReader(reader io.Reader) (JsObject, error)</a></dd>
				
				
			
				
				<dd><a href="#NumberType">type NumberType</a></dd>
				
				
			
				
				<dd><a href="#Slice">type Slice</a></dd>
				
				
			
				
				<dd><a href="#Stack">type Stack</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#NewStack">func NewStack() *Stack</a></dd>
				
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.Clear">func (s *Stack) Clear()</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.GetOOA">func (s *Stack) GetOOA() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.IsEmpty">func (s *Stack) IsEmpty() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.Pop">func (s *Stack) Pop() *Value</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.Push">func (s *Stack) Push(v *Value)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.Size">func (s *Stack) Size() int</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Stack.Top">func (s *Stack) Top() *Value</a></dd>
				
			
				
				<dd><a href="#StackValuer">type StackValuer</a></dd>
				
				
			
				
				<dd><a href="#Value">type Value</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Get">func Get(json []byte, param string) *Value</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#GetFromJsObject">func GetFromJsObject(object JsObject, param string) *Value</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#NewVal">func NewVal(a interface{}) *Value</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#NewValue">func NewValue() *Value</a></dd>
				
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.AppendSlice">func (v *Value) AppendSlice(vv ...*Value)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsBool">func (v *Value) GetAsBool() (result bool, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsBoolIgnore">func (v *Value) GetAsBoolIgnore() (result bool)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsFloat64">func (v *Value) GetAsFloat64() (result float64, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsFloat64Ignore">func (v *Value) GetAsFloat64Ignore() (result float64)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsInt">func (v *Value) GetAsInt() (result int, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsInt8">func (v *Value) GetAsInt8() (result int8, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsIntIgnore">func (v *Value) GetAsIntIgnore() (result int)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsObject">func (v *Value) GetAsObject() (result JsObject, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsObjectIgnore">func (v *Value) GetAsObjectIgnore() JsObject</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsSlice">func (v *Value) GetAsSlice() (result Slice, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsSliceIgnore">func (v *Value) GetAsSliceIgnore() Slice</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsString">func (v *Value) GetAsString() (string, error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsStringIgnore">func (v *Value) GetAsStringIgnore() string</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsUint">func (v *Value) GetAsUint() (result uint, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsUint8">func (v *Value) GetAsUint8() (result uint8, err error)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.GetAsUintIgnore">func (v *Value) GetAsUintIgnore() (result uint)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsBool">func (v *Value) IsBool() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsFloat64">func (v *Value) IsFloat64() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsInt">func (v *Value) IsInt() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsInt8">func (v *Value) IsInt8() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsNull">func (v *Value) IsNull() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsNumber">func (v *Value) IsNumber() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsObject">func (v *Value) IsObject() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsSlice">func (v *Value) IsSlice() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsString">func (v *Value) IsString() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsUint">func (v *Value) IsUint() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsUint8">func (v *Value) IsUint8() bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.IsWhichNumType">func (v *Value) IsWhichNumType(numberType NumberType) bool</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsBool">func (v *Value) SetAsBool(b bool)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsFloat64">func (v *Value) SetAsFloat64(f float64)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsInt">func (v *Value) SetAsInt(I int)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsInt8">func (v *Value) SetAsInt8(I int8)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsNumber">func (v *Value) SetAsNumber(a interface{}) error</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsObject">func (v *Value) SetAsObject(a JsObject)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsSlice">func (v *Value) SetAsSlice(s Slice)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsString">func (v *Value) SetAsString(value string)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsUint">func (v *Value) SetAsUint(I uint)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetAsUint8">func (v *Value) SetAsUint8(I uint8)</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetNull">func (v *Value) SetNull()</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.SetValue">func (v *Value) SetValue(a interface{})</a></dd>
				
					
					<dd>&nbsp; &nbsp; <a href="#Value.WhichNumType">func (v *Value) WhichNumType() (NumberType, bool)</a></dd>
				
			
				
				<dd><a href="#WhatsType">type WhatsType</a></dd>
				
				
			
			
			</dl>
			</div><!-- #manual-nav -->

		
		<div id="pkg-examples">
			<h3>Examples</h3>
			<dl>
			
			<dd><a class="exampleLink" href="#example_">Package</a></dd>
			
			<dd><a class="exampleLink" href="#example_Get">Get</a></dd>
			
			<dd><a class="exampleLink" href="#example_GetFromJsObject">GetFromJsObject</a></dd>
			
			<dd><a class="exampleLink" href="#example_GetJsObject">GetJsObject</a></dd>
			
			<dd><a class="exampleLink" href="#example_GetJsObjectByBufReader">GetJsObjectByBufReader</a></dd>
			
			<dd><a class="exampleLink" href="#example_GetJsObjectByReader">GetJsObjectByReader</a></dd>
			
			</dl>
		</div>
		

		
			<h3>Package files</h3>
			<p>
			<span style="font-size:90%">
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go">analystack.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/assemble.go">assemble.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/deserialize.go">deserialize.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/doc.go">doc.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go">jsonValue.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/newtypes.go">newtypes.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/token.go">token.go</a>
			
				<a href="/src/github.com/GuoYuefei/myjson/src/myjson/util.go">util.go</a>
			
			</span>
			</p>
		
		</div><!-- .expanded -->
		</div><!-- #pkg-index -->

		<div id="pkg-callgraph" class="toggle" style="display: none">
		<div class="collapsed">
			<h2 class="toggleButton" title="Click to show Internal Call Graph section">Internal call graph ▹</h2>
		</div> <!-- .expanded -->
		<div class="expanded">
			<h2 class="toggleButton" title="Click to hide Internal Call Graph section">Internal call graph ▾</h2>
			<p>
			  In the call graph viewer below, each node
			  is a function belonging to this package
			  and its children are the functions it
			  calls&mdash;perhaps dynamically.
			</p>
			<p>
			  The root nodes are the entry points of the
			  package: functions that may be called from
			  outside the package.
			  There may be non-exported or anonymous
			  functions among them if they are called
			  dynamically from another package.
			</p>
			<p>
			  Click a node to visit that function's source code.
			  From there you can visit its callers by
			  clicking its declaring <code>func</code>
			  token.
			</p>
			<p>
			  Functions may be omitted if they were
			  determined to be unreachable in the
			  particular programs or tests that were
			  analyzed.
			</p>
			<!-- Zero means show all package entry points. -->
			<ul style="margin-left: 0.5in" id="callgraph-0" class="treeview"></ul>
		</div>
		</div> <!-- #pkg-callgraph -->

		
			<h2 id="pkg-constants">Constants</h2>
			
				<p>
------------一些设置常量---------------
</p>

				<pre>const <span id="NumLayer">NumLayer</span> <a href="/pkg/builtin/#int">int</a> = 4 <span class="comment">//一般不会超过四层嵌套，节约内存</span>
</pre>
			
		
		
		
			
			
			<h2 id="CompressJson">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/util.go?s=3100:3135#L104">CompressJson</a>
				<a class="permalink" href="#CompressJson">&#xb6;</a>
			</h2>
			<pre>func CompressJson(bs []<a href="/pkg/builtin/#byte">byte</a>) []<a href="/pkg/builtin/#byte">byte</a></pre>
			<p>
Compress json
</p>

			
			

		
		
			
			
			<h2 id="JsObject">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/newtypes.go?s=627:660#L18">JsObject</a>
				<a class="permalink" href="#JsObject">&#xb6;</a>
			</h2>
			<p>
Define an alias, this type is a js object, in fact, is what the js object should look like
There is a point to determine that the value of the map must be of type Value. In fact,
you can think of this type as a recursive structure.
</p>

			<pre>type JsObject = map[<a href="/pkg/builtin/#string">string</a>]*<a href="#Value">Value</a></pre>

			

			

			
			
			

			
				
				<h3 id="GetJsObject">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/deserialize.go?s=461:508#L7">GetJsObject</a>
					<a class="permalink" href="#GetJsObject">&#xb6;</a>
				</h3>
				<pre>func GetJsObject(json []<a href="/pkg/builtin/#byte">byte</a>) (<a href="#JsObject">JsObject</a>, <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
Basic functions, the underlying functions, also easier to use
According to the byte array parsed into the corresponding JsObject, if successful, the return value of error is nil, otherwise return the corresponding error
</p>

				<div id="example_GetJsObject" class="toggle">
	<div class="collapsed">
		<p class="exampleHeading toggleButton">▹ <span class="text">Example</span></p>
	</div>
	<div class="expanded">
		<p class="exampleHeading toggleButton">▾ <span class="text">Example</span></p>
		
		
		
			<p>Code:</p>
			<pre class="code">str := &#34;{\&#34;name\&#34;: \&#34;solomon\&#34;,\&#34;Addr\&#34;: 3304,\&#34;Array\&#34;:[1,2,3,4],\&#34;ob\&#34;: {\&#34;sex\&#34;:true,\&#34;cc\&#34;:\&#34;cc\&#34;}}&#34;
jso, err := GetJsObject([]byte(str))
if err != nil {
    <span class="comment">//do something</span>
}
fmt.Println(jso[&#34;name&#34;].GetAsStringIgnore())

<span class="comment"></pre>
			
			<p>Output:</p>
			<pre class="output">solomon
</pre>
			
		
	</div>
</div>

				
			
				
				<h3 id="GetJsObjectByBufReader">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/deserialize.go?s=703:770#L18">GetJsObjectByBufReader</a>
					<a class="permalink" href="#GetJsObjectByBufReader">&#xb6;</a>
				</h3>
				<pre>func GetJsObjectByBufReader(reader *<a href="/pkg/bufio/">bufio</a>.<a href="/pkg/bufio/#Reader">Reader</a>) (<a href="#JsObject">JsObject</a>, <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
Get Js object according to bufio.Reader
Return situation is the same as func GetJsObject
</p>

				<div id="example_GetJsObjectByBufReader" class="toggle">
	<div class="collapsed">
		<p class="exampleHeading toggleButton">▹ <span class="text">Example</span></p>
	</div>
	<div class="expanded">
		<p class="exampleHeading toggleButton">▾ <span class="text">Example</span></p>
		
		
		
			<p>Code:</p>
			<pre class="code">file, _ := os.Open(&#34;xx.json&#34;)
buf := bufio.NewReader(file)
jso, err := GetJsObjectByBufReader(buf)
if err != nil {
    <span class="comment">//do something</span>
}
fmt.Println(jso[&#34;key1&#34;].GetAsIntIgnore())

<span class="comment"></pre>
			
			<p>Output:</p>
			<pre class="output">12
</pre>
			
		
	</div>
</div>

				
			
				
				<h3 id="GetJsObjectByReader">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/deserialize.go?s=1078:1138#L33">GetJsObjectByReader</a>
					<a class="permalink" href="#GetJsObjectByReader">&#xb6;</a>
				</h3>
				<pre>func GetJsObjectByReader(reader <a href="/pkg/io/">io</a>.<a href="/pkg/io/#Reader">Reader</a>) (<a href="#JsObject">JsObject</a>, <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
Get Js Object according to io.Reader
Return situation is the same as func GetJsObject
</p>

				<div id="example_GetJsObjectByReader" class="toggle">
	<div class="collapsed">
		<p class="exampleHeading toggleButton">▹ <span class="text">Example</span></p>
	</div>
	<div class="expanded">
		<p class="exampleHeading toggleButton">▾ <span class="text">Example</span></p>
		
		
		
			<p>Code:</p>
			<pre class="code">file, _ := os.Open(&#34;xx.json&#34;)
jso, err := GetJsObjectByReader(file)
if err != nil {
    <span class="comment">//do something</span>
}
fmt.Println(jso[&#34;key1&#34;].GetAsIntIgnore())

<span class="comment"></pre>
			
			<p>Output:</p>
			<pre class="output">12
</pre>
			
		
	</div>
</div>

				
			

			
		
			
			
			<h2 id="NumberType">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/newtypes.go?s=217:236#L1">NumberType</a>
				<a class="permalink" href="#NumberType">&#xb6;</a>
			</h2>
			<p>
----------这个是jsonValue.go需要定义的简单结构---------------
</p>

			<pre>type NumberType <a href="/pkg/builtin/#int">int</a></pre>

			
				<p>
Array, Object, True, False as a special number type
</p>

				<pre>const (
    <span id="Null">Null</span> <a href="#NumberType">NumberType</a> = <a href="/pkg/builtin/#iota">iota</a>
    <span id="Uint">Uint</span>
    <span id="Int">Int</span>
    <span id="Uint8">Uint8</span>
    <span id="Int8">Int8</span>
    <span id="Float64">Float64</span>
    <span id="Array">Array</span>
    <span id="Object">Object</span>
    <span id="Bool">Bool</span>
    <span id="Str">Str</span>
)</pre>
			

			

			
			
			

			

			
		
			
			
			<h2 id="Slice">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/newtypes.go?s=794:815#L22">Slice</a>
				<a class="permalink" href="#Slice">&#xb6;</a>
			</h2>
			<p>
There is a point to determine that the data in the slice must be of type Value
it can be thought of as a recursive structure.
</p>

			<pre>type Slice = []*<a href="#Value">Value</a></pre>

			

			

			
			
			

			

			
		
			
			
			<h2 id="Stack">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=5114:5308#L214">Stack</a>
				<a class="permalink" href="#Stack">&#xb6;</a>
			</h2>
			<p>
This is a stack that can store any type
Depends on the Value type
</p>

			<pre>type Stack struct {
    <span class="comment">// contains filtered or unexported fields</span>
}</pre>

			

			

			
			
			

			
				
				<h3 id="NewStack">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=5325:5347#L225">NewStack</a>
					<a class="permalink" href="#NewStack">&#xb6;</a>
				</h3>
				<pre>func NewStack() *<a href="#Stack">Stack</a></pre>
				<p>
New a Stack
</p>

				
				
			

			
				
				<h3 id="Stack.Clear">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=6156:6179#L285">Clear</a>
					<a class="permalink" href="#Stack.Clear">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) Clear()</pre>
				
				
				
				
			
				
				<h3 id="Stack.GetOOA">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=6339:6368#L292">GetOOA</a>
					<a class="permalink" href="#Stack.GetOOA">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) GetOOA() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
If it is judged whether the Value type that Push enters represents this array or an object,
the default is the object.
</p>

				
				
				
			
				
				<h3 id="Stack.IsEmpty">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=5408:5438#L230">IsEmpty</a>
					<a class="permalink" href="#Stack.IsEmpty">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) IsEmpty() <a href="/pkg/builtin/#bool">bool</a></pre>
				
				
				
				
			
				
				<h3 id="Stack.Pop">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=5895:5923#L262">Pop</a>
					<a class="permalink" href="#Stack.Pop">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) Pop() *<a href="#Value">Value</a></pre>
				
				
				
				
			
				
				<h3 id="Stack.Push">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=5493:5523#L237">Push</a>
					<a class="permalink" href="#Stack.Push">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) Push(v *<a href="#Value">Value</a>)</pre>
				
				
				
				
			
				
				<h3 id="Stack.Size">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=6106:6132#L281">Size</a>
					<a class="permalink" href="#Stack.Size">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) Size() <a href="/pkg/builtin/#int">int</a></pre>
				
				
				
				
			
				
				<h3 id="Stack.Top">func (*Stack) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=6016:6044#L274">Top</a>
					<a class="permalink" href="#Stack.Top">&#xb6;</a>
				</h3>
				<pre>func (s *<a href="#Stack">Stack</a>) Top() *<a href="#Value">Value</a></pre>
				
				
				
				
			
		
			
			
			<h2 id="StackValuer">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/analystack.go?s=4688:4962#L194">StackValuer</a>
				<a class="permalink" href="#StackValuer">&#xb6;</a>
			</h2>
			
			<pre>type StackValuer interface {
    <span class="comment">//移除并取得栈顶元素</span>
    Pop() *<a href="#Value">Value</a>
    <span class="comment">//只取得栈顶元素</span>
    Top() *<a href="#Value">Value</a>
    <span class="comment">//压入栈</span>
    Push(b *<a href="#Value">Value</a>)
    <span class="comment">//清空栈</span>
    Clear()
    <span class="comment">//是否为空 空返回true，否则返回false</span>
    IsEmpty() <a href="/pkg/builtin/#bool">bool</a>
    <span class="comment">//获取栈中元素的个数</span>
    Size() <a href="/pkg/builtin/#int">int</a>
}</pre>

			

			

			
			
			

			

			
		
			
			
			<h2 id="Value">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=244:308#L6">Value</a>
				<a class="permalink" href="#Value">&#xb6;</a>
			</h2>
			<p>
js.string = go.string
js.number = go.float64...
js.null = go.nil
js.bool = go.bool
js.array = go.array
js.object = go.map / object
</p>

			<pre>type Value struct {
    <span class="comment">// contains filtered or unexported fields</span>
}</pre>

			

			

			
			
			

			
				
				<h3 id="Get">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/deserialize.go?s=2313:2355#L69">Get</a>
					<a class="permalink" href="#Get">&#xb6;</a>
				</h3>
				<pre>func Get(json []<a href="/pkg/builtin/#byte">byte</a>, param <a href="/pkg/builtin/#string">string</a>) *<a href="#Value">Value</a></pre>
				<p>
Get the value of Value according to the para parameter
str1 := &#34;{\&#34;name\&#34;:\&#34;gyf\&#34;,\&#34;age\&#34;:\&#34;12\&#34;,\&#34;ids\&#34;:{\&#34;id1\&#34;:\&#34;1\&#34;, \&#34;id2\&#34;:\&#34;2\&#34;}}&#34;
Such as the above json string as a [] byte parameter
&#34;ids.id1&#34; as the param parameter
The result is a pointer to NewVal(&#34;1&#34;)
If you need to get the final result, just refer to the Document of the Value type.
</p>

				<div id="example_Get" class="toggle">
	<div class="collapsed">
		<p class="exampleHeading toggleButton">▹ <span class="text">Example</span></p>
	</div>
	<div class="expanded">
		<p class="exampleHeading toggleButton">▾ <span class="text">Example</span></p>
		
		
		
			<p>Code:</p>
			<pre class="code">str := &#34;{\&#34;name\&#34;: \&#34;solomon\&#34;,\&#34;Addr\&#34;: 3304,\&#34;Array\&#34;:[1,2,3,4],\&#34;ob\&#34;: {\&#34;sex\&#34;:true,\&#34;cc\&#34;:\&#34;cc\&#34;}}&#34;
value := Get([]byte(str), &#34;ob.cc&#34;)
fmt.Println(value.GetAsStringIgnore())

<span class="comment"></pre>
			
			<p>Output:</p>
			<pre class="output">cc
</pre>
			
		
	</div>
</div>

				
			
				
				<h3 id="GetFromJsObject">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/deserialize.go?s=1401:1459#L43">GetFromJsObject</a>
					<a class="permalink" href="#GetFromJsObject">&#xb6;</a>
				</h3>
				<pre>func GetFromJsObject(object <a href="#JsObject">JsObject</a>, param <a href="/pkg/builtin/#string">string</a>) *<a href="#Value">Value</a></pre>
				<p>
Get the contents of JsObject according to param
Refer to the annotation data of the Get function
</p>

				<div id="example_GetFromJsObject" class="toggle">
	<div class="collapsed">
		<p class="exampleHeading toggleButton">▹ <span class="text">Example</span></p>
	</div>
	<div class="expanded">
		<p class="exampleHeading toggleButton">▾ <span class="text">Example</span></p>
		<p>It is recommended to use this function more.
</p>
		
		
			<p>Code:</p>
			<pre class="code">str := &#34;{\&#34;name\&#34;: \&#34;solomon\&#34;,\&#34;Addr\&#34;: 3304,\&#34;Array\&#34;:[1,2,3,4],\&#34;ob\&#34;: {\&#34;sex\&#34;:true,\&#34;cc\&#34;:\&#34;cc\&#34;}}&#34;
jso, err := GetJsObject([]byte(str))
if err != nil {
    <span class="comment">//do something</span>
}
rst := GetFromJsObject(jso, &#34;ob.sex&#34;)
if rst.IsBool() {
    fmt.Println(rst.GetAsBoolIgnore())
}

<span class="comment"></pre>
			
			<p>Output:</p>
			<pre class="output">true
</pre>
			
		
	</div>
</div>

				
			
				
				<h3 id="NewVal">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=553:586#L18">NewVal</a>
					<a class="permalink" href="#NewVal">&#xb6;</a>
				</h3>
				<pre>func NewVal(a interface{}) *<a href="#Value">Value</a></pre>
				<p>
Provide an arbitrary type of parameter &#39;a&#39;
Returns a *type type representing Returns a *type type representing the value of any type &#39;a&#39;
</p>

				
				
			
				
				<h3 id="NewValue">func <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=362:384#L12">NewValue</a>
					<a class="permalink" href="#NewValue">&#xb6;</a>
				</h3>
				<pre>func NewValue() *<a href="#Value">Value</a></pre>
				<p>
Returns a *Value type representing an empty type
</p>

				
				
			

			
				
				<h3 id="Value.AppendSlice">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=12824:12865#L466">AppendSlice</a>
					<a class="permalink" href="#Value.AppendSlice">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) AppendSlice(vv ...*<a href="#Value">Value</a>)</pre>
				<p>
用于更新Slice
</p>

				
				
				
			
				
				<h3 id="Value.GetAsBool">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=10407:10459#L365">GetAsBool</a>
					<a class="permalink" href="#Value.GetAsBool">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsBool() (result <a href="/pkg/builtin/#bool">bool</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the value v can represent a Boolean type then the first return value returns the value represented by v,
and the second error return value returns nil
</p>

				
				
				
			
				
				<h3 id="Value.GetAsBoolIgnore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=10658:10705#L374">GetAsBoolIgnore</a>
					<a class="permalink" href="#Value.GetAsBoolIgnore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsBoolIgnore() (result <a href="/pkg/builtin/#bool">bool</a>)</pre>
				<p>
A dangerous function,
try to use the IsBool function before using this function.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsFloat64">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=8857:8915#L294">GetAsFloat64</a>
					<a class="permalink" href="#Value.GetAsFloat64">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsFloat64() (result <a href="/pkg/builtin/#float64">float64</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the variable v can be returned as an float64 type, the value is returned as an float64,
and the second error return value returns nil
Returns 0 if the float64 type cannot be returned, and the second return value returns the corresponding error.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsFloat64Ignore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=9444:9497#L318">GetAsFloat64Ignore</a>
					<a class="permalink" href="#Value.GetAsFloat64Ignore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsFloat64Ignore() (result <a href="/pkg/builtin/#float64">float64</a>)</pre>
				<p>
If the variable v can be returned as an float64 type, the value is returned as an float64,
otherwise the largest unsigned integer will be converted to a float64 type return
</p>

				
				
				
			
				
				<h3 id="Value.GetAsInt">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=6216:6266#L198">GetAsInt</a>
					<a class="permalink" href="#Value.GetAsInt">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsInt() (result <a href="/pkg/builtin/#int">int</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the variable v can be returned as an int type, the value is returned as an int,
and the second error return value returns nil
Returns 0 if the int type cannot be returned, and the second return value returns the corresponding error.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsInt8">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=7936:7988#L264">GetAsInt8</a>
					<a class="permalink" href="#Value.GetAsInt8">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsInt8() (result <a href="/pkg/builtin/#int8">int8</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the variable v can be returned as an int8 type, the value is returned as an int8,
and the second error return value returns nil
Returns 0 if the int8 type cannot be returned, and the second return value returns the corresponding error.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsIntIgnore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=6611:6656#L216">GetAsIntIgnore</a>
					<a class="permalink" href="#Value.GetAsIntIgnore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsIntIgnore() (result <a href="/pkg/builtin/#int">int</a>)</pre>
				<p>
If the variable v can be returned as an int type, the value is returned as an int,
otherwise the largest integer is returned.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsObject">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=11425:11483#L409">GetAsObject</a>
					<a class="permalink" href="#Value.GetAsObject">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsObject() (result <a href="#JsObject">JsObject</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the value v can represent a JsObject type then the first return value returns the value represented by v,
and the second error return value returns nil
</p>

				
				
				
			
				
				<h3 id="Value.GetAsObjectIgnore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=11806:11850#L423">GetAsObjectIgnore</a>
					<a class="permalink" href="#Value.GetAsObjectIgnore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsObjectIgnore() <a href="#JsObject">JsObject</a></pre>
				<p>
User-friendly, this method ignores error
If the variable v can be returned as an JsObject type, the value is returned as an JsObject,
otherwise nil will return
</p>

				
				
				
			
				
				<h3 id="Value.GetAsSlice">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=12318:12372#L442">GetAsSlice</a>
					<a class="permalink" href="#Value.GetAsSlice">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsSlice() (result <a href="#Slice">Slice</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the value v can represent a []*Value type then the first return value returns the value represented by v,
and the second error return value returns nil
</p>

				
				
				
			
				
				<h3 id="Value.GetAsSliceIgnore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=12694:12734#L458">GetAsSliceIgnore</a>
					<a class="permalink" href="#Value.GetAsSliceIgnore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsSliceIgnore() <a href="#Slice">Slice</a></pre>
				<p>
User-friendly, this method ignores error
If the variable v can be returned as an []*Value type, the value is returned as an []*Value,
otherwise nil will return
</p>

				
				
				
			
				
				<h3 id="Value.GetAsString">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=1550:1595#L52">GetAsString</a>
					<a class="permalink" href="#Value.GetAsString">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsString() (<a href="/pkg/builtin/#string">string</a>, <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
The value is returned as a string, because there may be cases where the value is not a string,
so the second return value is used to return whether an error has occurred.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsStringIgnore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=2020:2062#L64">GetAsStringIgnore</a>
					<a class="permalink" href="#Value.GetAsStringIgnore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsStringIgnore() <a href="/pkg/builtin/#string">string</a></pre>
				<p>
The value is returned as a string type and the occurrence of the error is ignored. Return an empty string if an error occurs
This method is to facilitate continuous calls
</p>

				
				
				
			
				
				<h3 id="Value.GetAsUint">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=7100:7152#L233">GetAsUint</a>
					<a class="permalink" href="#Value.GetAsUint">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsUint() (result <a href="/pkg/builtin/#uint">uint</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the variable v can be returned as an uint type, the value is returned as an uint,
and the second error return value returns nil
Returns 0 if the uint type cannot be returned, and the second return value returns the corresponding error.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsUint8">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=8390:8444#L279">GetAsUint8</a>
					<a class="permalink" href="#Value.GetAsUint8">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsUint8() (result <a href="/pkg/builtin/#uint8">uint8</a>, err <a href="/pkg/builtin/#error">error</a>)</pre>
				<p>
If the variable v can be returned as an byte type, the value is returned as an byte,
and the second error return value returns nil
Returns 0 if the byte type cannot be returned, and the second return value returns the corresponding error.
</p>

				
				
				
			
				
				<h3 id="Value.GetAsUintIgnore">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=7481:7528#L249">GetAsUintIgnore</a>
					<a class="permalink" href="#Value.GetAsUintIgnore">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) GetAsUintIgnore() (result <a href="/pkg/builtin/#uint">uint</a>)</pre>
				<p>
If the variable v can be returned as an uint type, the value is returned as an uint,
otherwise the largest unsigned integer is returned.
</p>

				
				
				
			
				
				<h3 id="Value.IsBool">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=10176:10205#L358">IsBool</a>
					<a class="permalink" href="#Value.IsBool">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsBool() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Return true if the value v can represent a boolean type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsFloat64">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=4953:4985#L154">IsFloat64</a>
					<a class="permalink" href="#Value.IsFloat64">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsFloat64() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type bool
Return true if it is a bool type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsInt">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=4401:4429#L136">IsInt</a>
					<a class="permalink" href="#Value.IsInt">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsInt() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type int
Return true if it is a int type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsInt8">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=4769:4798#L148">IsInt8</a>
					<a class="permalink" href="#Value.IsInt8">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsInt8() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type int8
Return true if it is a int8 type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsNull">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=9919:9948#L343">IsNull</a>
					<a class="permalink" href="#Value.IsNull">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsNull() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
if v.value equal nil ,return true
</p>

				
				
				
			
				
				<h3 id="Value.IsNumber">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=2481:2512#L76">IsNumber</a>
					<a class="permalink" href="#Value.IsNumber">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsNumber() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type Number
Return true if it is a Number type, otherwise return false
Only int, uint, int8, uint8(byte), float64 types are supported here.
</p>

				
				
				
			
				
				<h3 id="Value.IsObject">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=11187:11218#L402">IsObject</a>
					<a class="permalink" href="#Value.IsObject">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsObject() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type Object
Return true if it is a Object type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsSlice">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=12081:12111#L435">IsSlice</a>
					<a class="permalink" href="#Value.IsSlice">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsSlice() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
begin Array = Slice
Determine whether v represents a variable of type Slice
Return true if it is a Slice type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsString">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=949:980#L33">IsString</a>
					<a class="permalink" href="#Value.IsString">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsString() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type string
Return true if it is a string type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsUint">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=4219:4248#L130">IsUint</a>
					<a class="permalink" href="#Value.IsUint">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsUint() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type uint
Return true if it is a Uint type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsUint8">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=4583:4613#L142">IsUint8</a>
					<a class="permalink" href="#Value.IsUint8">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsUint8() <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
Determine whether v represents a variable of type byte
Return true if it is a byte type, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.IsWhichNumType">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=3949:4007#L121">IsWhichNumType</a>
					<a class="permalink" href="#Value.IsWhichNumType">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) IsWhichNumType(numberType <a href="#NumberType">NumberType</a>) <a href="/pkg/builtin/#bool">bool</a></pre>
				<p>
The parameter is provided with a type tag,
Return true if the type provided by the argument is the type of the value v, otherwise return false
</p>

				
				
				
			
				
				<h3 id="Value.SetAsBool">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=10857:10890#L383">SetAsBool</a>
					<a class="permalink" href="#Value.SetAsBool">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsBool(b <a href="/pkg/builtin/#bool">bool</a>)</pre>
				<p>
set the value v to b
</p>

				
				
				
			
				
				<h3 id="Value.SetAsFloat64">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=5446:5485#L171">SetAsFloat64</a>
					<a class="permalink" href="#Value.SetAsFloat64">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsFloat64(f <a href="/pkg/builtin/#float64">float64</a>)</pre>
				<p>
Assign a value to the variable v, the assignment type is float64
</p>

				
				
				
			
				
				<h3 id="Value.SetAsInt">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=5568:5599#L176">SetAsInt</a>
					<a class="permalink" href="#Value.SetAsInt">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsInt(I <a href="/pkg/builtin/#int">int</a>)</pre>
				<p>
Assign a value to the variable v, the assignment type is int
</p>

				
				
				
			
				
				<h3 id="Value.SetAsInt8">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=5800:5833#L186">SetAsInt8</a>
					<a class="permalink" href="#Value.SetAsInt8">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsInt8(I <a href="/pkg/builtin/#int8">int8</a>)</pre>
				<p>
Assign a value to the variable v, the assignment type is int8
</p>

				
				
				
			
				
				<h3 id="Value.SetAsNumber">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=5171:5219#L160">SetAsNumber</a>
					<a class="permalink" href="#Value.SetAsNumber">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsNumber(a interface{}) <a href="/pkg/builtin/#error">error</a></pre>
				<p>
Because the user-inputted a may not be a numeric type, there may be an assignment error.
Only accept five types uint int int8 uint8 float64
</p>

				
				
				
			
				
				<h3 id="Value.SetAsObject">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=11007:11046#L396">SetAsObject</a>
					<a class="permalink" href="#Value.SetAsObject">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsObject(a <a href="#JsObject">JsObject</a>)</pre>
				<p>
set the value v to a
</p>

				
				
				
			
				
				<h3 id="Value.SetAsSlice">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=12974:13009#L474">SetAsSlice</a>
					<a class="permalink" href="#Value.SetAsSlice">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsSlice(s <a href="#Slice">Slice</a>)</pre>
				<p>
Set the value v to s
</p>

				
				
				
			
				
				<h3 id="Value.SetAsString">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=1179:1220#L44">SetAsString</a>
					<a class="permalink" href="#Value.SetAsString">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsString(value <a href="/pkg/builtin/#string">string</a>)</pre>
				<p>
Receive a parameter of type string
The variable v will be assigned the value of the parameter
</p>

				
				
				
			
				
				<h3 id="Value.SetAsUint">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=5683:5716#L181">SetAsUint</a>
					<a class="permalink" href="#Value.SetAsUint">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsUint(I <a href="/pkg/builtin/#uint">uint</a>)</pre>
				<p>
Assign a value to the variable v, the assignment type is uint
</p>

				
				
				
			
				
				<h3 id="Value.SetAsUint8">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=5917:5952#L191">SetAsUint8</a>
					<a class="permalink" href="#Value.SetAsUint8">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetAsUint8(I <a href="/pkg/builtin/#uint8">uint8</a>)</pre>
				<p>
Assign a value to the variable v, the assignment type is byte
</p>

				
				
				
			
				
				<h3 id="Value.SetNull">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=10032:10057#L351">SetNull</a>
					<a class="permalink" href="#Value.SetNull">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetNull()</pre>
				<p>
Set the value v to nil
</p>

				
				
				
			
				
				<h3 id="Value.SetValue">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=729:768#L25">SetValue</a>
					<a class="permalink" href="#Value.SetValue">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) SetValue(a interface{})</pre>
				<p>
Provide an arbitrary type of parameter &#39;a&#39;
Then v.value = a
mean &#39;v&#39; now starts to represent the value of &#39;a&#39;
</p>

				
				
				
			
				
				<h3 id="Value.WhichNumType">func (*Value) <a href="/src/github.com/GuoYuefei/myjson/src/myjson/jsonValue.go?s=3060:3109#L91">WhichNumType</a>
					<a class="permalink" href="#Value.WhichNumType">&#xb6;</a>
				</h3>
				<pre>func (v *<a href="#Value">Value</a>) WhichNumType() (<a href="#NumberType">NumberType</a>, <a href="/pkg/builtin/#bool">bool</a>)</pre>
				<p>
Returns the specific type of the type Number, when the value v is not the Number type,
return the second return value returns false, otherwise the second return value returns true
The first return value returns the specific number type
</p>

				
				
				
			
		
			
			
			<h2 id="WhatsType">type <a href="/src/github.com/GuoYuefei/myjson/src/myjson/newtypes.go?s=1376:1396#L48">WhatsType</a>
				<a class="permalink" href="#WhatsType">&#xb6;</a>
			</h2>
			<p>
As a unique identifier for a keyword, you can distinguish {}[]:,&#34;
</p>

			<pre>type WhatsType = <a href="/pkg/builtin/#int">int</a></pre>

			
				
				<pre>const (
    <span id="TNone">TNone</span> <a href="#WhatsType">WhatsType</a> = <a href="/pkg/builtin/#iota">iota</a>
    <span class="comment">//左大括号</span>
    <span id="TBracesL">TBracesL</span>
    <span class="comment">//右大</span>
    <span id="TBracesR">TBracesR</span>
    <span class="comment">//中左</span>
    <span id="TSquareL">TSquareL</span>
    <span class="comment">//中右括号</span>
    <span id="TSquareR">TSquareR</span>
    <span class="comment">//引号</span>
    <span id="TQuotation">TQuotation</span>
    <span class="comment">//冒号</span>
    <span id="TColon">TColon</span>
    <span class="comment">//逗号</span>
    <span id="TComma">TComma</span>
)</pre>
			

			

			
			
			

			

			
		
	

	







<div id="footer">
Build version go1.10.3.<br>
Except as <a href="https://developers.google.com/site-policies#restrictions">noted</a>,
the content of this page is licensed under the
Creative Commons Attribution 3.0 License,
and code is licensed under a <a href="/LICENSE">BSD license</a>.<br>
<a href="/doc/tos.html">Terms of Service</a> |
<a href="http://www.google.com/intl/en/policies/privacy/">Privacy Policy</a>
</div>

</div><!-- .container -->
</div><!-- #page -->

<!-- TODO(adonovan): load these from <head> using "defer" attribute? -->
<script type="text/javascript" src="/lib/godoc/jquery.js"></script>
<script type="text/javascript" src="/lib/godoc/jquery.treeview.js"></script>
<script type="text/javascript" src="/lib/godoc/jquery.treeview.edit.js"></script>


<script type="text/javascript" src="/lib/godoc/playground.js"></script>

<script>var goVersion = "go1.10.3";</script>
<script type="text/javascript" src="/lib/godoc/godocs.js"></script>

</body>
</html>




