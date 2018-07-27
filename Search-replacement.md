<p><a href="http://vim.wikia.com/wiki/Search_and_replace" rel="nofollow">http://vim.wikia.com/wiki/Search_and_replace</a>
<a href="http://vim.wikia.com/wiki/Search_and_replace_in_multiple_buffers" rel="nofollow">http://vim.wikia.com/wiki/Search_and_replace_in_multiple_buffers</a></p>
<table>
<thead>
<tr>
<th align="left">Command</th>
<th align="center">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">:s/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' in the current line.</td>
</tr>
<tr>
<td align="left">:%s/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' in all the lines.</td>
</tr>
<tr>
<td align="left">:5,12s/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' for all lines from line 5 to line 12 (inclusive).</td>
</tr>
<tr>
<td align="left">:'a,'bs/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' for all lines from mark a to mark b inclusive (see Note below).</td>
</tr>
<tr>
<td align="left">:'&lt;,'&gt;s/foo/bar/g</td>
<td align="center">When compiled with +visual, change each 'foo' to 'bar' for all lines within a visual selection. Vim automatically appends the visual selection range ('&lt;,'&gt;) for any ex command when you select an area and enter :. Also, see Note below.</td>
</tr>
<tr>
<td align="left">:.,$s/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' for all lines from the current line (.) to the last line ($) inclusive.</td>
</tr>
<tr>
<td align="left">:.,+2s/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' for the current line (.) and the two next lines (+2).</td>
</tr>
<tr>
<td align="left">:g/^baz/s/foo/bar/g</td>
<td align="center">Change each 'foo' to 'bar' in each line starting with 'baz'.</td>
</tr>
<tr>
<td align="left">--</td>
<td align="center">--</td>
</tr>
<tr>
<td align="left">:arg *.py</td>
<td align="center">All *.py files in current directory.</td>
</tr>
<tr>
<td align="left">:argadd *.md</td>
<td align="center">And all  *.md files.</td>
</tr>
<tr>
<td align="left">:arg</td>
<td align="center">Optional: Display the current arglist.</td>
</tr>
<tr>
<td align="left">:argdo %s/pattern/replace/ge | update</td>
<td align="center">Search and replace in all files in arglist.</td>
</tr>
</tbody>
</table>