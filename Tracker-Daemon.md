<p>The MuWire Tracker Daemon or <strong>mwtrackerd</strong> for short is a project to enable anyone to create a website indexing MuWire hashes similar to how torrent sites work.  The daemon will track the availability of a file on the MuWire network, enabling the site operator to remove any entries that are no longer available.</p>
<p>The daemon does not have a GUI, but exposes a JSON-RPC interface.  The methods to the interface are documented below.</p>
<h3>
<a id="user-content-building-and-running" class="anchor" href="#building-and-running" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Building and running</h3>
<p>Type <code>./gradlew clean tracker:bootRun</code></p>
<p>The first time the daemon runs it will launch a setup wizard which will ask you about the ports of your i2p router, what port and network interface you want to use for the JSON-RPC endpoint.</p>
<p>Let's say you have selected port 12345 on localhost.  To verify your daemon is up and running, you can issue the following command:</p>
<pre><code>curl  -d '{"id":0,"method":"status"}' http://localhost:12345/tracker
</code></pre>
<p>If everything is fine, you should see a response like</p>
<pre><code>{"jsonrpc":"2.0","id":0,"result":{"status":"Running","connections":20,"swarms":0}}
</code></pre>
<h3>
<a id="user-content-how-does-it-work" class="anchor" href="#how-does-it-work" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>How does it work</h3>
<p>The daemon "tracks" hashes of files in two ways:</p>
<ol>
<li>by issuing queries in the MuWire network</li>
<li>by pinging hosts that may have the file.</li>
</ol>
<h3>
<a id="user-content-json-rpc-api" class="anchor" href="#json-rpc-api" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>JSON-RPC API</h3>
<h4>
<a id="user-content-status" class="anchor" href="#status" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>"status"</h4>
<p>This method returns an object that contains the current status of the daemon, the number of connections to the MuWire network and how many swarms it is tracking.</p>
<h4>
<a id="user-content-track" class="anchor" href="#track" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>"track"</h4>
<p>This method takes as a parameter the string representation of the hash of the file to be tracked and starts tracking it.  It returns null.  Example use:</p>
<pre><code>curl  -d '{"id":0,"method":"track", "params":["hnInliLVsFQNR26fr~pvs7qnmT~~l787nCK9dQshkpg="]}' http://localhost:12345/tracker
{"jsonrpc":"2.0","id":0,"result":null}
</code></pre>
<h4>
<a id="user-content-forget" class="anchor" href="#forget" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>"forget"</h4>
<p>This method is the opposite of the track method.  It takes as a parameter the hash of the file and forgets all about it.  It returns true if any swarms were forgotten and false if the file wasn't tracked to begin with.  Example use:</p>
<pre><code>curl  -d '{"id":0,"method":"forget", "params":["RZnnD8-r1MBWlAKePRYYyudvHSI6naHuNR2gZ5sHIJQ="]}' http://localhost:12345/tracker
{"jsonrpc":"2.0","id":0,"result":true}
</code></pre>
<h4>
<a id="user-content-info" class="anchor" href="#info" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>"info"</h4>
<p>This method returns information about a file that is being tracked, like who are the seeders and who are the leechers, also how many "unknown" hosts are in the swarm.  Unknown hosts are those who have not been queried yet.</p>
<p>Example use:</p>
<pre><code>curl  -d '{"id":0,"method":"info", "params":["RZnnD8-r1MBWlAKePRYYyudvHSI6naHuNR2gZ5sHIJQ="]}' http://localhost:12345/tracker
{"jsonrpc":"2.0","id":0,"result":{"seeders":[],"leechers":[],"unknown":1}}
</code></pre>
<h3>
<a id="user-content-spring-boot-attenuator" class="anchor" href="#spring-boot-attenuator" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Spring Boot Attenuator</h3>
<p>mwtrackerd uses Spring Boot and exposes an Attenuator endpoint that shows information such as memory usage, cpu usage and so on.  To find out more google for "Spring Boot Attenuator"</p>
<h3>
<a id="user-content-configuration-options" class="anchor" href="#configuration-options" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Configuration options</h3>
<p>The configuration for the daemon is split in three files, all of which reside in <code>$HOME/.mwtrackerd</code>.  They are:</p>
<ul>
<li>
<code>MuWire.properties</code> - the only property that matters in this file is the <code>nickname</code> with which your tracker identifies itself to the MuWire network.</li>
<li>
<code>i2p.properties</code> - i2cp properties to pass to the router, also the host:port of the i2p router to connect to.</li>
<li>
<code>tracker.properties</code> - properties specific to the tracker.  Read below for more information.</li>
</ul>
<p>In the <code>tracker.properties</code> the following properties are currently recognized:</p>
<ul>
<li>
<code>tracker.jsonRpc.iface</code> - the network interface to bind the JSON-RPC endpoint to.</li>
<li>
<code>tracker.jsonRpc.port</code> - the port to listen on for JSON-RPC requests</li>
<li>
<code>tracker.swarmParameters.queryInterval</code> - how often to kick off queries for the tracked files on the MuWire network.  Value is in hours.  Default is 1 hour.</li>
<li>
<code>tracker.swarmParameters.pingParallel</code> - how many hosts to ping at the same time.  Default is 5</li>
<li>
<code>tracker.swarmParameters.pingInterval</code> - do not ping the same host more often than this interval.  Value is in minutes, default is 15.</li>
<li>
<code>tracker.swarmParameters.expiry</code> - how long to wait before declaring a host is dead if it hasn't responded to our pings.  Value is in minutes.  Default is 60</li>
<li>
<code>tracker.swarmParameters.pingTimeout</code> - how long to wait for a response to a ping before counting it as failed.  Value is in seconds, default is 20</li>
<li>
<code>tracker.swarmParameters.maxFailures</code> - do not consider a host to be dead until they have failed to respond to our pings this many times.  Default is 3.</li>
</ul>