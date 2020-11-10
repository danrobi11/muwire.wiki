<p>Since version 0.5.8 MuWire supports phrases in search terms.  If you surround several words in quotation marks, you will only see results that match all those words in that order, either in the file name or in the comment.</p>
<p>You can also mix phrases with regular keywords, as demonstrated in the example below</p>
<h3>
<a id="user-content-examples" class="anchor" href="#examples" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Examples</h3>
<p>Let's say you have three shared files:</p>
<ol>
<li>"My Siamese cat videos.avi"</li>
<li>"Videos of my Siamese cat.avi"</li>
<li>"Cat videos of my Siamese.avi"</li>
</ol>
<p>Then the following searches will return the following results:</p>
<ul>
<li>
<code>cat videos</code> - 1,2,3</li>
<li>
<code>"cat videos"</code> - 1,3</li>
<li>
<code>"siamese cat videos"</code> - 1</li>
<li>
<code>siamese "cat videos"</code> - 1,3</li>
</ul>