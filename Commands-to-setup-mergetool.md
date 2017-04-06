```
git config --global --add merge.tool meld
git config --global --add mergetool.meld.path "C:/Program Files (x86)/Meld/Meld.exe"
git config --global --add mergetool.meld.trustExitCode false

git config --global --add diff.guitool meld
git config --global --add difftool.meld.path "C:/Program Files (x86)/Meld/Meld.exe"
git config --global --add difftool.meld.trustExitCode false

git mergetool
```
