<p>MuWire uses a Markov based algorithm to control connectivity between nodes.</p>
<p>We consider three states that MuWire connections can be in at any given time:</p>
<ul>
<li>(S)UCCESSFUL</li>
<li>(R)EJECTED</li>
<li>(F)AILED</li>
</ul>
<p>Every state has 3 transition probabilities to reach any state ( fully meshed ).</p>
<ul>
<li>S-&gt;S, S-&gt;R and S-&gt;F</li>
<li>R-&gt;S, R-&gt;R and R-&gt;F</li>
<li>F-&gt;S, F-&gt;R and F-&gt;F</li>
</ul>
<p>The 9 state transition probabilities ( STP ) are adjusted during runtime and initially have the following values:</p>
<ul>
<li>0.5, 0.0 and 0.5</li>
<li>0.5, 0.0 and 0.5</li>
<li>0.5, 0.0 and 0.5</li>
</ul>
<p>We record state transitions in a database histogram and continuously adjust them according to their relative frequency ( non-stationary distribution )</p>
<p>A) We take the current state ( initially SUCCESSFUL )</p>
<p>B) We predict the next connection attempt and initiate it.</p>
<p>C) The result ( observed state ) gets recorded into the db creating a sequence of transition states.</p>
<p>D) We update the current state to be the observed state.</p>
<p>E) Finally we re-calculate the 9 STP's according to their frequency in the db history.</p>
<p>we then start at A) again</p>
<p>The general characteristics of this algorithm are:</p>
<ul>
<li>Starts out with a stationary distribution</li>
<li>After a certain amount of samples have been recorded STP's are being updated constantly</li>
<li>Nodes with good connectivity are favored as connection attempts with higher STP's are more likely to occur</li>
<li>Accommodates for short and long term connectivity characteristics</li>
<li>Nodes that fail constantly will eventually reach a FF STP of 1.0 so they will not be connected any more</li>
</ul>
<p>After a node has reached a certain FF STP threshold ( currently fixed at 95% ) it is considered to be hopeless and is therefore purged from the history connection table.</p>
<p>No further outgoing connection attempts are made to this node.</p>
<p>If however at any point in the future the hopeless node is able to reconnect with us ( incoming connection ) it will be treated according to the initial SUCCESSFUL state conditions.</p>