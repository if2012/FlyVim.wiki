<p><strong>如果VIM版本低于8.1需要重新安装VIM:</strong></p>
<p>1.卸载VIM</p>
<div><pre>sudo apt remove vim vim-runtime gvim
sudo apt remove vim-tiny vim-common vim-gui-common vim-nox</pre></div>
<p>2.安装依赖</p>
<div><pre>sudo apt install libncurses5-dev libgnome2-dev libgnomeui-dev \
libgtk2.0-dev libatk1.0-dev libbonoboui2-dev \
libcairo2-dev libx11-dev libxpm-dev libxt-dev python-dev \
python3-dev ruby-dev lua5.1 liblua5.1-dev libperl-dev git</pre></div>
<p>3.安装VIM</p>
<p>如果你用的不是vim 8.1，请确保下面的 <code>VIMRUNTIMEDIR</code> 变量正确，如果编译过，请先 <code>make distclean</code></p>
<div><pre><span>cd</span> <span>~</span>
git clone https://github.com/vim/vim.git
<span>cd</span> vim
./configure --with-features=huge --enable-multibyte --enable-rubyinterp=yes --enable-python3interp=yes --with-python3-config-dir=/usr/local/lib/python3.6/config-3.6m-x86_64-linux-gnu --enable-perlinterp=yes --enable-luainterp=yes --enable-gui=gtk2 --enable-cscope --prefix=/usr/local
make VIMRUNTIMEDIR=/usr/local/share/vim/vim81
sudo checkinstall</pre></div>
<p><strong>安装FlyVim（请确保curl已经安装）</strong></p>
<p><a href="https://github.com/starifly/FlyVim#install" rel="nofollow">https://github.com/starifly/FlyVim#install</a></p>
<p><strong>安装YCM -- 已替换为coc.nvim（请确保cmake、clang已经安装，如果缺少其它系统组件请自行安装）:</strong></p>
<p>1.获取YCM</p>
<div><pre><span>cd</span> <span>~</span>/.vim/bundle
git clone --recursive https://github.com/Valloric/YouCompleteMe.git
<span>cd</span> <span>~</span>/.vim/bundle/YouCompleteMe
git submodule update --init --recursive</pre></div>
<p>2.下载clang（7.0以上版本）</p>
<p>从 <a href="http://llvm.org/releases/download.html" rel="nofollow">http://llvm.org/releases/download.html</a> 下载对应系统的clang（已经编译好的Pre-Built Binaries）
解压到 <code>~/ycm_temp/llvm_root_dir</code> 文件夹</p>
<div><pre><span>cd</span> <span>~</span>
mkdir -p ycm_temp/llvm_root_dir
<span>cd</span> ycm_temp/llvm_root_dir
sudo cp -r <span>*</span> /usr/local</pre></div>
<p>3.安装YCM</p>
<div><pre><span>cd</span> <span>~</span>
mkdir ycm_build
<span>cd</span> ycm_build/
cmake -G <span><span>"</span>Unix Makefiles<span>"</span></span> -DPATH_TO_LLVM_ROOT=<span>~</span>/ycm_temp/llvm_root_dir -DUSE_PYTHON2=OFF <span>.</span>  <span>~</span>/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp
or cmake -G <span><span>"</span>Unix Makefiles<span>"</span></span> -DEXTERNAL_LIBCLANG_PATH=/usr/local/lib/libclang.so -DUSE_PYTHON2=OFF <span>.</span>  <span>~</span>/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/
or cmake -G <span><span>"</span>Unix Makefiles<span>"</span></span> -DUSE_SYSTEM_LIBCLANG=ON -DUSE_PYTHON2=OFF <span>.</span>  <span>~</span>/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/
cmake --build <span>.</span> --target ycm_core --config Release</pre></div>
<p>4.安装regex模块（可选）</p>
<div><pre><span>cd</span> <span>~</span>
mkdir regex_build
<span>cd</span> regex_build
cmake -G <span><span>"</span>Unix Makefiles<span>"</span></span> <span>.</span> <span>~</span>/.vim/bundle/YouCompleteMe/third_party/ycmd/third_party/cregex
cmake --build <span>.</span> --target _regex --config Release</pre></div>
<p><strong>安装coc.nvim</strong></p>
<p>1.安装依赖</p>
<div><pre>
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
apt-get install -y nodejs
npm i --registry https://registry.npm.taobao.org install -g yarn
npm config set registry https://registry.npm.taobao.org
</pre></div>