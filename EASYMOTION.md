<h2 id="yong-fa-1-tiao-zhuan-dao-dang-qian-guang-biao-qian-hou-de-wei-zhi-wb">用法1: 跳转到当前光标前后的位置(w/b)</h2>
<p>快捷键<code>&lt;leader&gt;&lt;leader&gt;w</code>(即<code>\\w</code>)和<code>&lt;leader&gt;&lt;leader&gt;b</code>(即<code>\\b</code>)</p>
<p>助记: <code>word</code> and <code>back</code></p>
<p>演示:</p>
<p><img alt="easy_motion_base.gif" src="http://www.wklken.me/imgs/vim/easy_motion_base.gif"/></p>
<h2 id="yong-fa-2-sou-suo-tiao-zhuan-s">用法2: 搜索跳转(s)</h2>
<p>快捷键<code>&lt;leader&gt;&lt;leader&gt;s</code>(即<code>\\s</code>), 然后输入要搜索的字母, 这个跳转是双向的</p>
<p>助记: <code>search</code></p>
<p>演示:</p>
<p><img alt="easy_motion_search.gif" src="http://www.wklken.me/imgs/vim/easy_motion_search.gif"/></p>
<h2 id="yong-fa-3-xing-ji-tiao-zhuan-jk">用法3: 行级跳转(jk)</h2>
<p>配置</p>
<div class="monokai"><pre><span></span>map &lt;Leader&gt;&lt;Leader&gt;j &lt;Plug&gt;(easymotion-j)
map &lt;Leader&gt;&lt;Leader&gt;k &lt;Plug&gt;(easymotion-k)
</pre></div>
<p>快捷键: <code>&lt;leader&gt;&lt;leader&gt;j</code>和<code>&lt;leader&gt;&lt;leader&gt;k</code>(即<code>\\j</code>和<code>\\k</code>)</p>
<p>助记: <code>hjkl</code>不解释</p>
<p>演示:</p>
<p><img alt="easy_motion_lines.gif" src="http://www.wklken.me/imgs/vim/easy_motion_lines.gif"/></p>
<h2 id="yong-fa-4-xing-nei-tiao-zhuan-hl">用法4: 行内跳转(hl)</h2>
<p>配置</p>
<div class="monokai"><pre><span></span>map &lt;Leader&gt;&lt;leader&gt;h &lt;Plug&gt;(easymotion-linebackward)
map &lt;Leader&gt;&lt;leader&gt;l &lt;Plug&gt;(easymotion-lineforward)
</pre></div>
<p>快捷键<code>&lt;leader&gt;&lt;leader&gt;h</code>和<code>&lt;leader&gt;&lt;leader&gt;l</code>(即<code>\\h</code>和<code>\\l</code>)</p>
<p>助记: <code>hjkl</code>不解释</p>
<p><img alt="easy_motion_inline.gif" src="http://www.wklken.me/imgs/vim/easy_motion_inline.gif"/></p>
<h2 id="yong-fa-5-zhong-fu-shang-yi-ci-dong-zuo">用法5: 重复上一次动作(.)</h2>
<p>配置</p>
<div class="monokai"><pre><span></span>map &lt;Leader&gt;&lt;leader&gt;. &lt;Plug&gt;(easymotion-repeat)
</pre></div>
<p>快捷键<code>&lt;leader&gt;&lt;leader&gt;.</code></p>
<p>助记: 同<code>repeat</code>插件....</p>
<p><img alt="easy_motion_repeat.gif" src="http://www.wklken.me/imgs/vim/easy_motion_repeat.gif"/></p>
<hr/>
<h2 id="zui-zhong-pei-zhi">最终配置</h2>
<div class="monokai"><pre><span></span>Bundle 'Lokaltog/vim-easymotion'
let g:EasyMotion_smartcase = 1
"let g:EasyMotion_startofline = 0 " keep cursor colum when JK motion
map &lt;Leader&gt;&lt;leader&gt;h &lt;Plug&gt;(easymotion-linebackward)
map &lt;Leader&gt;&lt;Leader&gt;j &lt;Plug&gt;(easymotion-j)
map &lt;Leader&gt;&lt;Leader&gt;k &lt;Plug&gt;(easymotion-k)
map &lt;Leader&gt;&lt;leader&gt;l &lt;Plug&gt;(easymotion-lineforward)
" 重复上一次操作, 类似repeat插件, 很强大
map &lt;Leader&gt;&lt;leader&gt;. &lt;Plug&gt;(easymotion-repeat)