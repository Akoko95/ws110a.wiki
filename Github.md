## github instruction
### 1. git remote add origin git@URL
git remote add 是新增遠端儲存庫的指令，origin 遠端庫的名稱，git 的慣例是主要追蹤的儲存庫都會叫 origin，當然取別的名字也可以。後方帶的是遠端庫的路徑，除了可以帶網址以外，如果想要把本機上其他的儲存庫當作遠端也是可以的。git 支援同時追蹤多個遠端版本庫，因此也沒有限制只能加一個。
### 2. git push origin master
git push 是推送指令，這條指令的意思是，推送(上傳)本地的 master 分支到 origin 遠端版本庫，同時遠端的分支也是叫做 master。
### 3. git push -u origin master
-u 代表推送時同時設定 upstream，也就是預設的追蹤遠端，之後要推送的時候就可以只打 git push，省掉 origin 和 master。但我一般還是建議全部都打，比較清楚自己到底推到哪裡去。
### 4. git pull origin master
當遠端版本庫有更新時，可以使用 git pull 將更新拉下來，有點類似 svn 的 update。
### 5. git clone git@URL
git pull 是已經有正在追蹤遠端的儲存庫時，但如果遠端是已經有紀錄的儲存庫，而本地又沒有正在追蹤的儲存庫時，可以使用 git clone 指令把遠端的儲存庫複製下來，之後就一樣是 push pull 的操作了。
