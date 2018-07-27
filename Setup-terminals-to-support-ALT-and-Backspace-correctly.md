<p>不管你在终端下使用 vim/neovim, emacs, nano 或者 zsh，你都会碰到使用 ALT 键的情况（终端下叫做 meta键），而由于历史原因，大部分终端软件的默认设置都无法正确使用 ALT 键。</p>
<p>要在终端下正确使用 ALT键最简单的做法是：首先将终端软件的 “使用 Alt键作为 Meta键” 的功能打开，意思是如果你在终端下按下 ALT+X，那么终端软件将会发送 <code>&lt;ESC&gt;x</code> 两个字节过去，字节码为：0x27, 0x78。</p>
<h2>
<a id="user-content-securecrt终端设置" class="anchor" href="#securecrt%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-securecrt终端设置" class="anchor" href="#securecrt%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>
<a id="user-content-securecrt终端设置" class="anchor" href="#securecrt%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>
<a id="user-content-securecrt终端设置" class="anchor" href="#securecrt%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>SecureCRT：终端设置</h2>
<p><img src="https://camo.githubusercontent.com/41e2308a16abfb0b57fe6d05a387c232e244be4d/687474703a2f2f736b7977696e64333030302e6769746875622e696f2f776f72642f696d616765732f76696d5f616c746d61705f322e706e67" alt=""></p>
<h2>
<a id="user-content-xshell4-终端设置" class="anchor" href="#xshell4-%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-xshell4-终端设置" class="anchor" href="#xshell4-%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>
<a id="user-content-xshell4-终端设置" class="anchor" href="#xshell4-%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>
<a id="user-content-xshell4-终端设置" class="anchor" href="#xshell4-%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>XShell4 终端设置</h2>
<p><img src="https://camo.githubusercontent.com/7e4287d82c7a10d5c8a304e6c74cd5ecac0d731f/687474703a2f2f736b7977696e64333030302e6769746875622e696f2f776f72642f696d616765732f76696d5f616c746d61705f312e706e67" alt=""></p>
<h2>
<a id="user-content-其他终端软件里" class="anchor" href="#%E5%85%B6%E4%BB%96%E7%BB%88%E7%AB%AF%E8%BD%AF%E4%BB%B6%E9%87%8C" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-其他终端软件里" class="anchor" href="#%E5%85%B6%E4%BB%96%E7%BB%88%E7%AB%AF%E8%BD%AF%E4%BB%B6%E9%87%8C"></a>
<a id="user-content-其他终端软件里" class="anchor" href="#%E5%85%B6%E4%BB%96%E7%BB%88%E7%AB%AF%E8%BD%AF%E4%BB%B6%E9%87%8C"></a>
<a id="user-content-其他终端软件里" class="anchor" href="#%E5%85%B6%E4%BB%96%E7%BB%88%E7%AB%AF%E8%BD%AF%E4%BB%B6%E9%87%8C"></a>其他终端软件里：</h2>
<ul>
<li>Putty/MinTTY 默认ALT+X 就是发送 <code>&lt;ESC&gt;x</code>过去</li>
<li>Mac下面的 iTerm2/Terminal.app 需要跟 XShell / SecureCRT一样设置一下</li>
<li>Ubuntu 下面的 GnomeTerminal 默认也是发送 <code>&lt;ESC&gt;x</code>过去的</li>
<li>任意平台下面的 xterm 可以配置 <code>~/.Xdefaults</code> 来设置这个行为。</li>
</ul>
<p>这样的话，终端里的软件就能识别你的 ALT 组合键了，设置好以后，你可以在终端下使用命令：</p>
<pre lang="text"><code>showkey -a
</code></pre>
<p>来查看自己的设置正确不，是不是按下 ALT_a 后正确发送了 0x1b, 0x61 两个字节过去了？</p>
<h2>
<a id="user-content-功能键超时" class="anchor" href="#%E5%8A%9F%E8%83%BD%E9%94%AE%E8%B6%85%E6%97%B6" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-功能键超时" class="anchor" href="#%E5%8A%9F%E8%83%BD%E9%94%AE%E8%B6%85%E6%97%B6"></a>
<a id="user-content-功能键超时" class="anchor" href="#%E5%8A%9F%E8%83%BD%E9%94%AE%E8%B6%85%E6%97%B6"></a>
<a id="user-content-功能键超时" class="anchor" href="#%E5%8A%9F%E8%83%BD%E9%94%AE%E8%B6%85%E6%97%B6"></a>功能键超时</h2>
<p>那么终端里按下 ALT_X 和先按 ESC 键再按 X键有什么区别呢？答案是没有区别，你在 emacs 中快速先后按下 ESC 和 v 的话，emacs 就会以为你按了 ALT_v，然后给你来个上翻页了。</p>
<p>远程主机一般靠超时来区别到底是 ALT_X 还是先按 ESC 再按 X 键，如果你 100 毫秒内先后发送了 ESC 和 X 过来，远程主机会识别成 ALT_X 键，否则识别成 ESC 和 X 两个键，这个超时时间可以设置，一般设置成 100ms 或者 50ms ，但不要低于 25ms，否则网络一卡可能有概率会判断错误。</p>
<p>在 Vim/NeoVim 中你可以通过 ttimeoutlen 来设置功能键超时检测为 50 毫秒，比如：</p>
<div><pre>:<span>set</span> <span>ttimeout</span> <span>ttimeoutlen</span><span>=</span><span>50</span></pre></div>
<p>而 tmux 中，也有类似配置，比如：</p>
<pre lang="text"><code>set-option -g escape-time 50
</code></pre>
<p>就连 ncurses 库中也有类似功能键超时检测的设置，来区别到底是功能键/组合键，还是数个单独的按键。这里你可能觉得这样靠超时检测很不可靠，那你要问 VT100, VT220 的标准制定者了。不过我个人常年设置成 50 毫秒后，连接到各种国内外速度不一的主机上并没有被网速慢把功能键卡成两个键的情况，应该是终端软件中本身也在尽量保证同一组按键序列能够尽量同时发送，所以我链接到国外 rtt=400 左右的主机上工作时，尽管网速经常不稳定，也没有发生错误识别的问题，那其他网速正常的主机就更不用担心了。</p>
<h2>
<a id="user-content-更友好的终端设置" class="anchor" href="#%E6%9B%B4%E5%8F%8B%E5%A5%BD%E7%9A%84%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-更友好的终端设置" class="anchor" href="#%E6%9B%B4%E5%8F%8B%E5%A5%BD%E7%9A%84%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>
<a id="user-content-更友好的终端设置" class="anchor" href="#%E6%9B%B4%E5%8F%8B%E5%A5%BD%E7%9A%84%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>
<a id="user-content-更友好的终端设置" class="anchor" href="#%E6%9B%B4%E5%8F%8B%E5%A5%BD%E7%9A%84%E7%BB%88%E7%AB%AF%E8%AE%BE%E7%BD%AE"></a>更友好的终端设置</h2>
<p>上面在 SecureCRT / XShell 中设置了将 alt 键作为发送 +ESC x 的 meta 键后，你会发现，终端软件中固有的一些 ALT 组合键全部失效了，比如原来在终端中 ALT_1 到 ALT_9 可以切换终端的 TAB，ALT_B 可以打开链接管理器，这下都全部用不了了，这是件比较坑爹的事情，能不能保留有限的几个 ALT 组合键给终端软件使用，剩下的全部当作 meta 键呢？答案是可以的，先取消终端里 ALT 当作 meta 键的设置，恢复成默认状态，然后打开终端软件 keymap 设置窗口，将你不需要保留的 ALT 组合键全部设置成发送 +ESC x 字符串。</p>
<p>那么一个个设置可能有些麻烦，对于 SecureCRT 的话，我生成了一个配置文件：</p>
<pre lang="text"><code>A	VK_A                	"\033a"
A	VK_D                	"\033d"
A	VK_E                	"\033e"
A	VK_G                	"\033g"
A	VK_H                	"\033h"
....
AS	VK_A                	"\033A"
AS	VK_B                	"\033B"
AS	VK_C                	"\033C"
AS	VK_D                	"\033D"
</code></pre>
<p>可以到 <a href="https://github.com/skywind3000/vim/blob/master/tools/conf/securecrt.key">这里</a> 下载现成的，在 keymap editor 窗口中加载进去即可。</p>
<p>这份 keymap 配置除了保留了 SecureCRT 常用的 ALT_1 - ALT_9 ，ALT_B, ALT_R 和 ALT_I 外，其他的 alt 组合都设置成了 +ESC x 的 meta 键序列。并且将 ALT_SHIFT_1 到 ALT_SHIFT_9 映射到了终端里的 +ESC 1 到 +ESC 9 ，也就是说你的 ALT+数字 被保留给软件切换TAB用了，而 ALT+SHIFT+数字 被映射成了终端链接中的 ALT+数字，这样在终端里碰到需要 ALT+数字 的地方，可以用 ALT+SHIFT+数字 来代替。</p>
<p>设置好以后，可以继续使用 Linux 下的 <code>showkey -a</code> 命令查看一下是否正常。</p>
<h2>
<a id="user-content-vim里识别-alt-键" class="anchor" href="#vim%E9%87%8C%E8%AF%86%E5%88%AB-alt-%E9%94%AE" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-vim里识别-alt-键" class="anchor" href="#vim%E9%87%8C%E8%AF%86%E5%88%AB-alt-%E9%94%AE"></a>
<a id="user-content-vim里识别-alt-键" class="anchor" href="#vim%E9%87%8C%E8%AF%86%E5%88%AB-alt-%E9%94%AE"></a>
<a id="user-content-vim里识别-alt-键" class="anchor" href="#vim%E9%87%8C%E8%AF%86%E5%88%AB-alt-%E9%94%AE"></a>Vim里识别 ALT 键</h2>
<p>前面在终端软件里配置好 ALT键，但是 Vim 的话，由于历史原因，需要在你的 vimrc 里加一段键盘码配置：</p>
<div><pre><span>function</span><span>!</span> <span>Terminal_MetaMode</span>(<span>mode</span>)
    <span>set</span> <span>ttimeout</span>
    <span>if</span> <span>$TMUX</span> <span>!=</span> <span><span>'</span><span>'</span></span>
        <span>set</span> <span>ttimeoutlen</span><span>=</span><span>30</span>
    <span>elseif</span> &amp;<span>ttimeoutlen</span><span> &gt; </span><span>80</span> <span>||</span> &amp;<span>ttimeoutlen</span> <span>&lt;=</span> <span>0</span>
        <span>set</span> <span>ttimeoutlen</span><span>=</span><span>80</span>
    <span>endif</span>
    <span>if</span> <span>has</span>(<span><span>'</span>nvim<span>'</span></span>) <span>||</span> <span>has</span>(<span><span>'</span>gui_running<span>'</span></span>)
        <span>return</span>
    <span>endif</span>
    <span>function</span><span>!</span> <span><span>s:</span>metacode</span>(<span>mode</span>, <span>key</span>)
        <span>if</span> <span><span>a:</span>mode</span> <span>==</span> <span>0</span>
            <span>exec</span> <span><span>"</span>set &lt;M-<span>"</span></span>.<span><span>a:</span>key</span>.<span><span>"</span>&gt;=<span>\e</span><span>"</span></span>.<span><span>a:</span>key</span>
        <span>else</span>
            <span>exec</span> <span><span>"</span>set &lt;M-<span>"</span></span>.<span><span>a:</span>key</span>.<span><span>"</span>&gt;=<span>\e</span>]{0}<span>"</span></span>.<span><span>a:</span>key</span>.<span><span>"</span>~<span>"</span></span>
        <span>endif</span>
    endfunc
    <span>for</span> <span>i</span> <span>in</span> <span>range</span>(<span>10</span>)
        <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>nr2char</span>(<span>char2nr</span>(<span><span>'</span>0<span>'</span></span>) <span>+</span> <span>i</span>))
    <span>endfor</span>
    <span>for</span> <span>i</span> <span>in</span> <span>range</span>(<span>26</span>)
        <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>nr2char</span>(<span>char2nr</span>(<span><span>'</span>a<span>'</span></span>) <span>+</span> <span>i</span>))
        <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>nr2char</span>(<span>char2nr</span>(<span><span>'</span>A<span>'</span></span>) <span>+</span> <span>i</span>))
    <span>endfor</span>
    <span>if</span> <span><span>a:</span>mode</span> <span>!=</span> <span>0</span>
        <span>for</span> <span>c</span> <span>in</span> [<span><span>'</span>,<span>'</span></span>, <span><span>'</span>.<span>'</span></span>, <span><span>'</span>/<span>'</span></span>, <span><span>'</span>;<span>'</span></span>, <span><span>'</span>[<span>'</span></span>, <span><span>'</span>]<span>'</span></span>, <span><span>'</span>{<span>'</span></span>, <span><span>'</span>}<span>'</span></span>]
            <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>c</span>)
        <span>endfor</span>
        <span>for</span> <span>c</span> <span>in</span> [<span><span>'</span>?<span>'</span></span>, <span><span>'</span>:<span>'</span></span>, <span><span>'</span>-<span>'</span></span>, <span><span>'</span>_<span>'</span></span>]
            <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>c</span>)
        <span>endfor</span>
    <span>else</span>
        <span>for</span> <span>c</span> <span>in</span> [<span><span>'</span>,<span>'</span></span>, <span><span>'</span>.<span>'</span></span>, <span><span>'</span>/<span>'</span></span>, <span><span>'</span>;<span>'</span></span>, <span><span>'</span>{<span>'</span></span>, <span><span>'</span>}<span>'</span></span>]
            <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>c</span>)
        <span>endfor</span>
        <span>for</span> <span>c</span> <span>in</span> [<span><span>'</span>?<span>'</span></span>, <span><span>'</span>:<span>'</span></span>, <span><span>'</span>-<span>'</span></span>, <span><span>'</span>_<span>'</span></span>]
            <span>call</span> <span><span>s:</span>metacode</span>(<span><span>a:</span>mode</span>, <span>c</span>)
        <span>endfor</span>
    <span>endif</span>
endfunc
<p><span>call</span> <span>Terminal_MetaMode</span>(<span>0</span>)</p></pre></div>
<p>然后你就可以正确在 Vim 映射 ALT 键了，如果使用本配置，在 <code>init/init-config.vim</code> 里已经有相关配置，不用额外设置。要深究原理的话可以见 <code>:help set-termcap</code> 以及：</p>
<p><a href="http://www.skywind.me/blog/archives/1846" rel="nofollow">http://www.skywind.me/blog/archives/1846</a></p>
<p>其他的诸如 emacs, nano 和 neovim 等都不需要额外设置。</p>
<h2>
<a id="user-content-终端里正确设置-bs-键" class="anchor" href="#%E7%BB%88%E7%AB%AF%E9%87%8C%E6%AD%A3%E7%A1%AE%E8%AE%BE%E7%BD%AE-bs-%E9%94%AE" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>
<a id="user-content-终端里正确设置-bs-键" class="anchor" href="#%E7%BB%88%E7%AB%AF%E9%87%8C%E6%AD%A3%E7%A1%AE%E8%AE%BE%E7%BD%AE-bs-%E9%94%AE"></a>
<a id="user-content-终端里正确设置-bs-键" class="anchor" href="#%E7%BB%88%E7%AB%AF%E9%87%8C%E6%AD%A3%E7%A1%AE%E8%AE%BE%E7%BD%AE-bs-%E9%94%AE"></a>
<a id="user-content-终端里正确设置-bs-键" class="anchor" href="#%E7%BB%88%E7%AB%AF%E9%87%8C%E6%AD%A3%E7%A1%AE%E8%AE%BE%E7%BD%AE-bs-%E9%94%AE"></a>终端里正确设置 BS 键</h2>
<p>还是 VT100 的历史原因，BACKSPACE 键和 CTRL-H 给混淆起来了，默认情况下，终端里不管按 CTRL-H 还是 BACKSPACE 时都是发送 ASCII 码为 0x08 的 <code>^H</code> 过去。导致我们想在 Vim/Emacs 中映射 CTRL-H 去干别的事情时会影响到 BACKSPACE 键的使用。</p>
<p>因此得按照 VT220 的新标准修改一下 BACKSPACE 的设置，让它发送 ASCII 码 0x7f 即 <code>^?</code> 过去：</p>
<ul>
<li>
<strong>SecureCRT</strong>: Session Options -&gt; Terminal -&gt; Emulation -&gt; Mapped Keys, 勾选 Backspace sends delete</li>
<li>
<strong>XShell</strong>: Properties -&gt; Terminal -&gt; Keyboard 里，把<code>&lt;BS&gt;</code>设置成 127，而 <code>&lt;DEL&gt;</code>设置成 VT220 Del</li>
<li>
<strong>Putty</strong>: 好像默认是 ^? 的不过需要到：Configuration -&gt; Terminal -&gt; Keyboard 下面下确认下 The Backspace key 是 Control-? (127)</li>
<li>
<strong>Terminal.app</strong>: 好像默认是发送 <code>^?</code> 的，你也可以到 Profiles Advanced 下面确认下 “Delete sends Control-H” 没有勾选。</li>
<li>
<strong>iTerm2</strong>: 默认也是发送 ^? 的，可以到 Profiles -&gt; Keys下面确认一下 “Delete key sends ^H” 没有被勾选。</li>
<li>
<strong>Gnome-Terminal</strong>: 默认发送 ^? 的，参见具体文本配置文件。</li>
<li>
<strong>MinTTY</strong>: 设置 vt220/xterm 的话，默认发送 ^? 的，似乎还不能改。</li>
</ul>
<p>你要深究原因的话，可以见：</p>
<p><a href="http://www.skywind.me/blog/archives/1857" rel="nofollow">http://www.skywind.me/blog/archives/1857</a></p>
<p>修改好以后可以继续运行：</p>
<div><pre>showkey -a</pre></div>
<p>检查一下，你的 BACKSPACE 键被按下时是否正确发送了 0x7f 字符过去。设置成功的话，终端下 CTRL-h 和 backspace 就不会出现混淆问题了。</p>