<h2 id="surround">surround</h2>
<p>作用: 快速给词加环绕符号,例如单引号/双引号/括号/成对标签等</p>
<h3 id="shi-yong">使用</h3>
<p>注意(括号, 左括号会加空格, 右括号不会)</p>
<p>示例:</p>
<div class="monokai"><pre><span></span># 替换: cs"'
"Hello world!" -&gt; 'Hello world!'
</p>
\# 替换-标签(t=tag): cst"
<span class="nt">&lt;a&gt;</span>abc<span class="nt">&lt;/a&gt;</span>  -&gt; "abc"
cst<span class="nt">&lt;html&gt;</span>

<span class="nt">&lt;a&gt;</span>abc<span class="nt">&lt;/a&gt;</span>  -&gt; <span class="nt">&lt;html&gt;</span>abc<span class="nt">&lt;/html&gt;</span>

\# 删除: ds"
"Hello world!" -&gt; Hello world!

\# 添加(ys=you surround): ysiw"
Hello -&gt; "Hello"

\# 添加: csw"
Hello -&gt; "Hello"

\# 添加-整行: yss"
Hello world -&gt; "Hello world"

\# ySS"
Hello world -&gt;
"
    hello world
"

\# 添加-两个词: veeS"
hello world -&gt; "hello world"

\# 添加-当前到行尾: ys$"

\# 左符号/右符号 =&gt; 带不带空格
cs([
(hello) -&gt; [ hello ]

cs(]
(hello) -&gt; [hello]
</pre></div>
<p>演示:</p>
<p><img alt="surround.gif" src="http://www.wklken.me/imgs/vim/surround.gif"/></p>
<hr/>
<h2 id="vim-repeat_1">vim-repeat</h2>
<p>作用: 重复一个插件的操作, 支持surround.vim, 通过 surround 操作之后的行为, <code>.</code>号重复</p>
<h3 id="shi-yong_1">使用</h3>
<p>演示:</p>
<p><img alt="repeat.gif" src="http://www.wklken.me/imgs/vim/repeat.gif"/></p>