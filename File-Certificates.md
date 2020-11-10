<p>Since MuWire version 0.5.8 you can issue certificates for the files you share.  A certificate is a proof that you shared the file, and anyone on the
network can verify that.</p>
<p><strong>WARNING</strong> Once issued a certificate cannot be revoked.  Even if you delete the certificate from your disk, others may have already gotten it.  Do not do this unless you are absolutely sure.  The GUI will warn you about this as well.</p>
<h3>
<a id="user-content-why-certificates-are-useful" class="anchor" href="#why-certificates-are-useful" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Why certificates are useful</h3>
<p>Certificates help you make a more informed decision whether to download a file or not.  Imagine the following scenario:</p>
<ol>
<li>Alice shares a file and issues a certificate for it.</li>
<li>Bob downloads the file from Alice and imports the certificate Allice issued.</li>
<li>Alice then goes offline.</li>
<li>Charlie comes online and searches for the same file.  Bob returns a search result which says the file has certificates associated with it.</li>
<li>Charlie fetches the certificate(s) and verifies that at some point Alice shared the given file.</li>
</ol>
<h3>
<a id="user-content-under-the-hood" class="anchor" href="#under-the-hood" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Under the hood</h3>
<p>A certificate is a signed document that contains a timestamp, the name of the file, the hash of the file and the identity of the person signing it.  If the file has a comment, the comment is stored in the certificate as well.  Because of that, if you change the comment you need to issue the certificate again.</p>
<p>Certificate files are stored in <code>$HOME/.MuWire/filecerts</code> and follow the naming convention <code>&lt;hash of file&gt;_&lt;issuer&gt;_&lt;timestamp&gt;.mwcert</code>.  You can view the certificates you have issued or imported with the Tools-&gt;Certificates menu.</p>