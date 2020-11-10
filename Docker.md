<p>The Docker image is based on the wonderful work in <a href="https://github.com/jlesage/docker-baseimage-gui">jlesage/docker-baseimage-gui</a>.
You can refer to it for environment variables to pass to the container.</p>
<p>If you don't want to use the image on dockerhub, build an image yourself.</p>
<div class="highlight highlight-source-shell"><pre>MUWIRE_VERSION=<span class="pl-s"><span class="pl-pds">`</span>awk -F <span class="pl-s"><span class="pl-pds">"</span>=<span class="pl-pds">"</span></span> <span class="pl-s"><span class="pl-pds">'</span>/^version/ { gsub(" ","") ; print $2}<span class="pl-pds">'</span></span> gradle.properties<span class="pl-pds">`</span></span>
docker build -t muwire:latest,muwire:<span class="pl-smi">${MUWIRE_VERSION}</span> <span class="pl-c1">.</span></pre></div>
<p><strong>Necessary configuration</strong></p>
<p>Since MuWire will be running in a container, it won't have direct access to the host's localhost.
By default, the wizard will choose <code>172.17.0.1</code> as the target host.
You'll need to open the I2CP port on that interface.
If you're running I2P on the localhost, navigate to <a href="http://localhost:7657/configi2cp" rel="nofollow">http://localhost:7657/configi2cp</a> and make the necessary changes.</p>
<p><img src="https://github.com/zlatinb/muwire/raw/master/images/i2cp_config.png" alt=""></p>
<p><strong>Running</strong></p>
<div class="highlight highlight-source-shell"><pre><span class="pl-c"><span class="pl-c">#</span> Create directories to put data into</span>
mkdir -p config incompletes output
docker run \
    -p 5800:5800 \
    -v ./config:/muwire/.MuWire \
    -v ./incompletes:/incompletes \
    -v ./output:/output \
    --name muwire \
    zlatinb/muwire</pre></div>
<p>You will then be able to access the muwire GUI over a browser at <a href="http://localhost:5800" rel="nofollow">http://localhost:5800</a></p>
<p><strong>Options</strong></p>
<table role="table">
<thead>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>-v ./config:/muwire/.MuWire</code></td>
<td>This is where the config files will be stored</td>
</tr>
<tr>
<td><code>-v ./incompletes:/incompletes</code></td>
<td>The <code>/incompletes</code> volume should be used to store MuWire's <strong>incomplete</strong> download/upload data *</td>
</tr>
<tr>
<td><code>-v ./output:/output</code></td>
<td>The <code>/output</code> volume should be used to store MuWire's download/upload data</td>
</tr>
</tbody>
</table>