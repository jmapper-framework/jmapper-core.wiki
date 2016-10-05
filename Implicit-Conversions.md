JMapper allows to perform implicitly mapping between primitive and / or wrapper types, structures, mapped and target objects.<br>Below are represented the conventions used to handle all those <b>conversions</b> that are <b>uncommon</b>:<br>
<table><thead><th><b>Conversion</b></th><th><b>Result</b></th></thead><tbody>
<tr><td>Boolean <code>-></code> Number</td><td>1 if Boolean is true, 0 if false</td></tr>
<tr><td>Boolean <code>-></code> Character/char</td><td>T if Boolean is true, F if false</td></tr>
<tr><td>String <code>-></code> Character/char</td><td>is taken the first character</td></tr>
<tr><td>Number <code>-></code> boolean</td><td>false if Number is equal to 0, true all other cases</td></tr>
<tr><td>Character/char <code>-></code> Boolean</td><td>true if Char is equal to T, false if Char is equal to F, null all other cases</td></tr>
<tr><td>Character/char <code>-></code> boolean</td><td>true if Char is equal to T, false all other cases</td></tr></tbody></table>

JMapper converts the arrays, collections and maps including their objects, for example (<code>&lt;--&gt;</code> means bidirectional):

<ul><li>from interface to implementation and vice versa<br>
<code>List &lt;--&gt; ArrayList</code>
<code>MyInterface &lt;--&gt; MyImplementation </code>
</li><li>between different interfaces<br>
<code>List &lt;--&gt; Set</code><br>
<code>Map &lt;--&gt; SortedMap</code>
</blockquote></li><li>between different implementations<br>
<code>ArrayList &lt;--&gt; HashSet</code><br>
<code>HashMap &lt;--&gt; TreeMap</code>
</li><li>a combination of the two previous<br>
<code>List &lt;--&gt; HashSet</code><br>
<code>HashMap &lt;--&gt; SortedMap</code>
</li><li>conversion of primitive/wrapper items<br>
<code>List&lt;String&gt; &lt;--&gt; HashSet&lt;Integer&gt;</code><br>
<code>HashMap&lt;Integer, String&gt; &lt;--&gt; SortedMap&lt;String, Integer&gt;</code>
</li><li>conversion of mapped items<br>
<code>List&lt;TargetObj&gt; &lt;--&gt; HashSet&lt;ConfigObj&gt;</code><br>
<code>HashMap&lt;Integer, ConfigObj&gt; &lt;--&gt; SortedMap&lt;String, TargetObj&gt;</code>
</li><li>conversion of primitive/wrapper arrays<br>
<code>String[] &lt;--&gt; Integer[]</code>
</li><li>conversion of mapped arrays<br>
<code>TargetObj[] &lt;--&gt; ConfigObj[]</code></blockquote></li></ul>

<ul><li>conversion between arrays and collections:<br>
<ul><li>structural<br>
<code>String[] &lt;--&gt; List&lt;String&gt;</code>
</li><li>with different primitive/wrapper types<br>
<code>String[] &lt;--&gt; List&lt;Integer&gt;</code>
</li><li>with configured items<br>
<code>TargetObj[] &lt;--&gt; List&lt;ConfigObj&gt;</code></blockquote></li></ul></li></ul>

Other conversions:
 * `String <-> StringBuilder`
 * `String <-> StringBuffer`
 * `String <-> Enum`
 * `Date <-> Calendar`