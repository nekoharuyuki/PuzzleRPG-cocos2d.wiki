# MacのターミナルでGitのブランチ名を表示する
## git-completion.bashをインストール
まずはgit-completion.bashをインストールする。  
* HomebrewでGitをインストールした状態の場合  
  `/usr/local/Cellar/git/1.7.4.2/etc/bash_completion.d/git-completion.bash` にある。

https://github.com/git/git/tree/master/contrib/completion  
上記から`git-completion.bash`を落としてきて、`/usr/local/git/contrib/completion/`に配置する。
  
`$ mkdir -p /usr/local/git/contrib/completion/`  
`$ mv git-completion.bash /usr/local/git/contrib/completion/`  
`$ wget https://raw.github.com/git/git/master/contrib/completion/git-prompt.sh`  
  
## .bashrc
次に.bashrcに以下の設定を記述する。  
  
`source /usr/local/git/contrib/completion/git-completion.bash`  
`GIT_PS1_SHOWDIRTYSTATE=true`  
`export PS1='\[\033[32m\]\u@\h\[\033[00m\]:\[\033[34m\]\w\[\033[31m\]$(__git_ps1)\[\033[00m\]\$ '`  
  
保存したら、.bashrcを反映させる。  
  
`$ source ~/.bashrc`  