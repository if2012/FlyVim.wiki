<p>golang third-party library auto-completion is invalid：</p>
<p>execute the vim-go command <code>:GoInstallBinaries</code>can be repaired，may report an error：</p>
<pre><code> error message： vim-go: gogetdoc not found. Installing github.com/zmb3/gogetdoc to folder /usr/local/opt/go/libexec/bin
 xxx timeout
</code></pre>
<p>possible cause is PATH configuration error，need to add $GOPATH/bin。which is:</p>
<pre><code> git clone https://github.com/golang/tools $GOPATH/golang.org/x/tools  # Install gotools directly
 export PATH=$GOPATH/bin:$PATH
</code></pre>
