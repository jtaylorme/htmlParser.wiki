
<body>
<h1>htmlParser — API Documentation</h1>
<p class="small">&nbsp;</p>

<div class="section">
  <h2>Overview</h2>
  <p>This header implements a lightweight HTML parser and DOM-like data structures with three main components:</p>
  <ul>
    <li><strong>HtmlElement</strong> — node structure representing elements and text ("plain") nodes.</li>
    <li><strong>HtmlDocument</strong> — thin wrapper around an HtmlElement root.</li>
    <li><strong>HtmlParser</strong> — streaming parser that turns HTML text into an HtmlDocument.</li>
  </ul>
  <p>The parser uses <code>std::shared_ptr&lt;HtmlElement&gt;</code> for node references and provides selection helpers (id/class/tag, and a lightweight SelectElement rule mechanism).</p>
</div>

<div class="section">
  <h2>Usage Example</h2>
  <pre><code>// parse a string into a document and query elements
HtmlParser parser;
auto doc = parser.Parse(html_string);
auto root = doc->GetRoot();

// find first element with id "main"
auto e = root->GetElementById("main");

// get all &lt;li&gt; elements under root
auto lis = root->GetElementByTagName("li");
for (auto &li : lis) {
    // li is std::shared_ptr&lt;HtmlElement&gt;
    std::string text = li->GetValue();
}
</code></pre>
</div>

<hr>



<div class="section">
  <h2>Class: <code>HtmlElement</code></h2>
  <p><strong>Type:</strong> <code>class HtmlElement : public enable_shared_from_this&lt;HtmlElement&gt;</code></p>
  <p><strong>Purpose:</strong> Represents a DOM node. It stores tag name, attributes, text value, class list, children and a weak parent pointer. Many selection and traversal helpers are implemented as member functions.</p>

  <h3>Constructors</h3>
  <ul>
    <li><code>HtmlElement()</code> — default</li>
    <li><code>HtmlElement(shared_ptr&lt;HtmlElement&gt; p)</code> — constructs a node and sets its parent to <code>p</code>.</li>
  </ul>

  <h3>Public traversal &amp; query methods</h3>

  <h4><code>GetAttribute(const std::string&amp; k)</code></h4>
  <p><strong>Returns:</strong> attribute value or empty string if missing.</p>
  <p>Example: <code>std::string href = node->GetAttribute("href");</code></p>

  <h4><code>SetAttribute(const std::string&amp; name, const std::string&amp; value)</code></h4>
  <p>Sets or removes an attribute. If <code>value</code> is empty the attribute is erased. Special handling: when setting the <code>"class"</code> attribute the internal <code>classlist</code> cache is rebuilt from whitespace-separated tokens.</p>

  <h4><code>GetAttributes()</code></h4>
  <p>Returns a copy of the attribute <code>std::map&lt;std::string,std::string&gt;</code>.</p>

  <h4><code>GetElementById(const std::string&amp; id)</code></h4>
  <p><strong>Returns:</strong> <code>shared_ptr&lt;HtmlElement&gt;</code> — the first element in this subtree whose <code>id</code> attribute equals <code>id</code>, or an empty shared_ptr if none found.</p>
  <p><strong>Behavior:</strong> Performs a depth-first traversal over children. Stops at the first match and returns it.</p>

  <h4><code>GetElementsById(const std::string&amp; id)</code></h4>
  <p>Returns a <code>std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;</code> containing <em>all</em> elements in this subtree with the given id (the implementation collects results via a helper).</p>

  <h4><code>GetElementsByClassName(const std::string&amp; name)</code></h4>
  <p>Returns a vector of elements with the CSS class <code>name</code>. (Uses a recursive helper to collect matches.)</p>

  <h4><code>GetClassList() const</code></h4>
  <p>Returns the parsed list of class tokens as <code>std::vector&lt;std::string&gt;</code>. This list is kept in sync when <code>SetAttribute("class", ...)</code> is used or when class-manipulation helpers below are called.</p>

  <h4><code>HasClass(const std::string&amp; cls)</code></h4>
  <p>Returns <code>true</code> if the element's class list contains <code>cls</code>.</p>

  <h4><code>AddClass/RemoveClass/ToggleClass/ClearClasses()</code></h4>
  <p>Convenience helpers to manipulate the element's class list and keep the <code>class</code> attribute string synchronized via <code>UpdateClassAttribute()</code>.</p>

  <h4><code>GetElementByTagName(const std::string&amp; name)</code></h4>
  <p>Public wrapper that returns a vector of all descendant elements whose tag name matches <code>name</code> (case-insensitive via <code>_stricmp</code> in the implementation). Delegates to the private recursive helper.</p>

  <h4><code>SelectElement(const std::string&amp; rule, std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;&amp; result)</code></h4>
  <p><strong>Purpose:</strong> A lightweight XPath-like selector. The implementation supports:
    <ul>
      <li>leading <code>/</code> and <code>//</code> rules</li>
      <li>attribute tests prefixed with <code>@</code></li>
      <li>simple equality and inequality <code>= / !=</code> inside bracketed expressions</li>
      <li>negation with <code>!</code> and class membership semantics for <code>class</code></li>
    </ul>
  </p>
  <p><strong>Notes:</strong> This is a bespoke, simplified selector engine — consult the implementation before relying on complex XPath features.</p>

  <h4><code>GetParent()</code></h4>
  <p>Returns a <code>shared_ptr&lt;HtmlElement&gt;</code> to the parent or empty if none.</p>

  <h4><code>GetSiblingNext(), GetSiblingPrev()</code></h4>
  <p>Return the next/previous sibling element or <code>nullptr</code> if not present. They identify the node in the parent's child vector and return the adjacent element.</p>

  <h4><code>GetChildren()</code></h4>
  <p>Returns a copy of the internal children vector: <code>std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;</code>.</p>

  <h4><code>SetInnerText(std::string text)</code></h4>
  <p>Replace the element's inner text. If there are no child nodes it creates a single text ("plain") child node and sets its value; otherwise it writes the value into the first child.</p>

  <h4><code>SetInnerHTML(std::shared_ptr&lt;HtmlElement&gt; tempRoot)</code></h4>
  <p>Replace current children with the children of the <code>tempRoot</code> element (used when parsing new HTML for insertion).</p>

  <h4><code>GetValue()</code></h4>
  <p>Returns the element's <code>value</code> member. If <code>value</code> is empty and the element has a single "plain" child, returns that child's value.</p>

  <h4><code>GetName()</code></h4>
  <p>Returns the element's tag name (a reference to the internal string).</p>

  <h4><code>text(), PlainStylize(std::string&amp;)</code></h4>
  <p>Produce a text-only representation of the subtree (strips markup). Special tags (<code>script/style</code>, etc.) are skipped. This is used by <code>text()</code> to extract readable text.</p>

  <h4><code>InnerHTML(), OuterHTML(), HtmlStylize(std::string&amp;)</code></h4>
  <p>Produce HTML serialization for the element (inner/outer). <code>HtmlStylize</code> is the recursive serializer; <code>InnerHTML</code> returns concatenation of serialized children or the element value when no children exist; <code>OuterHTML</code> wraps with start/end tags and attributes.</p>

  <h3 class="small">Notes about case sensitivity</h3>
  <p>Tag name comparisons use <code>_stricmp</code> inside the header implementation (case-insensitive).</p>
</div>

<hr>

<div class="section">
  <h2>Private helpers (selected)</h2>
  <h4><code>GetElementsByClassName(const std::string&amp; cls, std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;&amp; result)</code></h4>
  <p>Recursive collector used by the public <code>GetElementsByClassName</code>.</p>

  <h4><code>GetElementsById(const std::string&amp; id, std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;&amp; result)</code></h4>
  <p>Builds an XPath using <code>EscapeForXPath</code> and delegates to <code>SelectElement</code> to collect matches (i.e. uses the selector engine).</p>

  <h4><code>GetElementByTagName(const std::string&amp; name, std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;&amp; result)</code></h4>
  <p>Recursive collector used by the public wrapper.</p>

  <h4><code>GetAllElement(std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;&amp; result)</code></h4>
  <p>Append all descendant elements into <code>result</code> (depth-first).</p>

  <h4><code>Parse(const std::string&amp; attr)</code></h4>
  <p>Parses an attribute string into the element's attribute map. Handles quoted values, whitespace separation and builds <code>classlist</code> when the <code>class</code> attribute is present.</p>

  <h4><code>InsertIfNotExists(...)</code></h4>
  <p>Utility to avoid duplicate pointers in result vectors (compares shared_ptr identity).</p>
</div>

<hr>

<div class="section">
  <h2>Class: <code>HtmlDocument</code></h2>
  <p><strong>Purpose:</strong> Thin wrapper holding the document root. Mostly delegates to the root element for querying and serialization.</p>

  <h4><code>HtmlDocument(shared_ptr&lt;HtmlElement&gt;&amp; root)</code></h4>
  <p>Constructs document wrapper around <code>root</code>.</p>

  <h4><code>GetRoot()</code></h4>
  <p>Returns a <code>shared_ptr&lt;HtmlElement&gt;</code> to the document root.</p>

  <h4><code>GetElementById/ GetElementsById / GetElementsByClassName / GetElementByTagName</code></h4>
  <p>Delegates to analogous methods on the root element.</p>

  <h4><code>SelectElement(const std::string&amp; rule, std::vector&lt;shared_ptr&lt;HtmlElement&gt;&gt;&amp; result)</code></h4>
  <p>Runs the lightweight selector starting from the root's children.</p>


<font FACE="Times New Roman" SIZE="5"><b>
<p ALIGN="CENTER">xPath-like Rule Options </p>
</b></font><font SIZE="3">
<p ALIGN="LEFT"></p>
<p ALIGN="LEFT">I have created a very strict rule structure but one which should 
rarely, if ever, keep you from accomplishing what is needed.</p>
<p ALIGN="LEFT"></p>
<p ALIGN="LEFT">1. All rules must start with / or //</p>
<p ALIGN="LEFT">2. The second token in the rule should be a tagName or * (all 
tags) Example: //DIV</p>
<p ALIGN="LEFT">3. The next part, if provided must be enclosed in brackets []</p>
<p ALIGN="LEFT">4. Within brackets the contents will look something like @id = 
'item' or contains(@id,&quot;it&quot;) or text(contains,&quot;Jacket&quot;)</p>
<p ALIGN="LEFT"></p>
<p ALIGN="LEFT">5. This currently doesn't support !. That is, negation. But 
plans are in place to add it.</p>
<p ALIGN="LEFT"></p>
<p ALIGN="LEFT">&nbsp;</p>
</font>
<table CELLSPACING="0" BORDER="0" CELLPADDING="2" WIDTH="1384" DIR="LTR">
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman"><b>
		<p ALIGN="CENTER">Rule Syntax</b></font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman"><b>
		<p ALIGN="CENTER">Description</b></font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman"><b>
		<p ALIGN="CENTER">Example</b></font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman"><b>
		<p ALIGN="CENTER">Matches</b></font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/tag</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Selects direct child elements </font>
		<font FACE="Times New Roman" COLOR="#008000"><b>(keep this thought on 
		all rules starting with &quot;/&quot;)</b></font><font FACE="Times New Roman"> 
		with a given tag name starting at the <b>document</b> root level. More 
		useful for XML.</font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/div</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">All &lt;div&gt; elements that are children.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//tag</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Selects all descendants with a given tag name (recursive 
		search)</font><font FACE="Times New Roman" COLOR="#008000"><b>(keep this 
		thought on all rules with &quot;//&quot;)</b></font><font FACE="Times New Roman">. 
		Normally would use this &quot;//&quot; over &quot;/&quot;.</font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//span</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">All &lt;span&gt; elements anywhere in descendants.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/*</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Wildcard — matches any tag name. </font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/*</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">All immediate children from current context.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//*</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Wildcard — matches any tag name in descendants.</font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//*</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">All descendants from current context.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//tag[@attr='value']</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Matches elements with a specific attribute equal to 
		value.</font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/a[@href='index.html']</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">&lt;a href=&quot;index.html&quot;&gt;.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//tag[@class='value']</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Matches elements if class in class list equals specific 
		value. </font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/div[@class='highlight']</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">&lt;div class=&quot;highlight bold&quot;&gt;.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//tag[contains(@attr,'substring')]</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Matches if attribute contains substring </font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/div[contains(@class,'login')]</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">&lt;div class=&quot;mylogin bold&quot;&gt;.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//tag[starts-with(@attr,'prefix')]</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Matches if attribute starts with prefix</font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/div[starts-with(@class,'bo')]</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">&lt;div class=&quot;mylogin bold&quot;&gt;.</font></td>
	</tr>
	<tr>
		<td WIDTH="17%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">//tag[ends-with(@attr,'suffix')]</font></td>
		<td WIDTH="42%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">Matches if attribute ends with suffix</font></td>
		<td WIDTH="16%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">/div[ends-with(@class,'ld')]</font></td>
		<td WIDTH="25%" VALIGN="MIDDLE"><font FACE="Times New Roman">
		<p ALIGN="LEFT">&lt;div class=&quot;mylogin bold&quot;&gt;.</font></td>
	</tr>
</table>
<font SIZE="3">
<p ALIGN="LEFT"></p>
</font>




  <h4><code>OuterHTML(), InnerHTML(), text()</code></h4>
  <p>Return document-level serialized HTML and text. <strong>Note:</strong> There is a bug in the header: <code>InnerHTML()</code> in the header calls itself recursively (returns <code>InnerHTML()</code>) which produces infinite recursion. It should call <code>root_->InnerHTML()</code> or <code>root_->HtmlStylize(...)</code>. Fix this if you use <code>InnerHTML()</code>.</p>
</div>

<hr>

<div class="section">
  <h2>Class: <code>HtmlParser</code></h2>
  <p><strong>Purpose:</strong> Stream-based parser that tokenizes HTML and constructs an <code>HtmlDocument</code>.</p>

  <h4><code>HtmlParser()</code></h4>
  <p>Constructor initializes a set of known self-closing tags (br, hr, img, ...).</p>

  <h4><code>Parse(const std::string&amp; data)</code></h4>
  <p>Convenience wrapper that calls <code>Parse(const char* data, size_t len)</code>.</p>

  <h4><code>Parse(const char* data, size_t len)</code></h4>
  <p>Parses the input buffer and returns <code>shared_ptr&lt;HtmlDocument&gt;</code>. The parser iterates input and on encountering a '&lt;' it calls <code>ParseElement</code>. The return value is a document wrapper around an internal root element.</p>

  <h4><code>ParseElement(size_t index, shared_ptr&lt;HtmlElement&gt;&amp; element)</code></h4>
  <p>Internal recursive routine that reads a tag, its attributes, text nodes and child elements. It supports:
    <ul>
      <li>comments &lt;!-- ... --&gt;</li>
      <li>processing instructions &lt;? ... ?&gt;</li>
      <li>self-closing tags (based on the initialized set)</li>
      <li>special handling for &lt;script&gt;, &lt;style&gt; and &lt;noscript&gt; to treat their contents as raw text</li>
    </ul>
  </p>

  <h4><code>SkipUntil(size_t index, const char* data)</code> and <code>SkipUntil(size_t index, char data)</code></h4>
  <p>Helpers that advance the parse index until a substring or character is encountered. Used for skipping comments or finding closing tags.</p>
</div>

<hr>

<div class="section">
  <h2>Examples and recommended usage patterns</h2>
  <p><strong>Basic parsing:</strong></p>
  <pre><code>HtmlParser parser;
auto doc = parser.Parse(htmlString);
auto root = doc->GetRoot();
auto links = root->GetElementsByTagName("a");
for (auto &ln : links) {
    std::string href = ln->GetAttribute("href");
}</code></pre>

  <p><strong>Modify inner HTML/text</strong></p>
  <pre><code>auto node = root->GetElementById("content");
HtmlParser parser2;
auto newDoc = parser2.Parse("&lt;div&gt;new content&lt;/div&gt;");
node->SetInnerHTML(newDoc->GetRoot());</code></pre>
</div>

<hr>

<div class="section">
  <h2>Known issues &amp; suggestions</h2>
  <ul>
    <li><strong>HtmlDocument::InnerHTML bug:</strong> as noted above, the implementation recursively calls itself. Replace <code>return InnerHTML();</code> with <code>return root_->InnerHTML();</code>.</li>
    <li><strong>Thread-safety:</strong> The parser and DOM are not thread-safe — shared_ptr is used for convenience but concurrent modifications will require synchronization.</li>
    <li><strong>Encoding:</strong> The parser treats input as raw bytes and uses <code>std::string</code> — it does not perform character-set conversions. Use UTF-8 input consistently.</li>
    <li><strong>Selector language:</strong> <code>SelectElement</code> implements a custom selector parser that is not full XPath — treat it as convenient but limited.</li>
  </ul>
</div>

<hr>

<div class="section">
  <h2>Global helper functions</h2>

  <h3><code>toLowerW(const std::wstring&amp;)</code></h3>
  <p><strong>Signature:</strong> <code>static std::wstring toLowerW(const std::wstring&amp; str)</code></p>
  <p>Returns a lower-case copy of the provided wide string. Uses <code>std::transform</code> with <code>::tolower</code>.</p>

  <h3><code>toLower(const std::string&amp;)</code></h3>
  <p><strong>Signature:</strong> <code>static std::string toLower(const std::string&amp; str)</code></p>
  <p>Returns a lower-case copy of the provided narrow string. Useful for case-insensitive comparisons of tag names and attributes.</p>

  <h3><code>EscapeForXPath(const std::string&amp;)</code></h3>
  <p><strong>Signature:</strong> <code>inline std::string EscapeForXPath(const std::string&amp; value)</code></p>
  <p>Returns a string suitable for embedding inside an XPath single-quoted literal. If the string contains no single quotes, it is returned unchanged; otherwise this function builds an <code>concat(...)</code> expression that preserves internal single quotes.</p>
  <pre><code>// Example:
EscapeForXPath("O'Reilly")  // returns: concat('O', "'", 'Reilly') style expression</code></pre>
</div>

<hr>

<div class="section">
  <h2>Appendix: quick reference (selected signatures)</h2>
  <pre><code>// HtmlElement (selected)
shared_ptr<HtmlElement> GetElementById(const std::string& id);
std::vector<shared_ptr<HtmlElement>> GetElementsById(const std::string& id);
std::vector<shared_ptr<HtmlElement>> GetElementsByClassName(const std::string& name);
std::vector<shared_ptr<HtmlElement>> GetElementByTagName(const std::string& name);
int SetInnerText(std::string text);
int SetInnerHTML(std::shared_ptr<HtmlElement> tempRoot);
std::string InnerHTML();
std::string OuterHTML();
std::string text();

// HtmlDocument
shared_ptr<HtmlElement> GetRoot();
std::vector<shared_ptr<HtmlElement>> GetElementByTagName(const std::string& name);

// HtmlParser
shared_ptr<HtmlDocument> Parse(const std::string& data);
</code></pre>
</div>

<footer class="small">
  <p>&nbsp;</p>
</footer>
</body>

````````