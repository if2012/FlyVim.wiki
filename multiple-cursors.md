<h2 id="shi-yong">使用</h2>
<p>默认快捷键</p>
<div class="monokai"><pre><span></span>ctrl+l 选中一个
ctrl+g 放弃一个, 回到上一个
ctrl+x 跳过当前选中, 选中下一个
esc    退出
</pre></div>
<p><img alt="multiple-cursors.gif" src="http://www.wklken.me/imgs/vim/multiple-cursors.gif"/></p>
<p>选中后, 可以进行增删替换<code>a/c/x</code>等</p>
<h2 id="zui-zhong-pei-zhi">最终配置</h2>
<div class="monokai"><pre><span></span>Bundle 'terryma/vim-multiple-cursors'
let g:multi_cursor_use_default_mapping=0
let g:multi_cursor_next_key='&lt;C-m&gt;'
let g:multi_cursor_prev_key='&lt;C-g&gt;'
let g:multi_cursor_skip_key='&lt;C-x&gt;'
let g:multi_cursor_quit_key='&lt;Esc&gt;'
</pre></div>