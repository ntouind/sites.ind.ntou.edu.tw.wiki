# Original ind.ntou.edu.tw reverse-engineering
## 磁碟分割設定
* /dev/da0s1a -> /
* /dev/da1s1e -> /home
* /dev/da2s1e -> /mail
* /dev/da0s1e -> /usr
* /dev/da0s1f -> /var
* procfs -> /proc

## 磁碟空間用量（擷取時間：2016/3/16）
`````
% df -h
Filesystem    Size   Used  Avail Capacity  Mounted on
/dev/da0s1a   5.9G   181M   5.3G     3%    /
/dev/da1s1e    33G    30G   443M    99%    /home
/dev/da2s1e    33G   5.0G    26G    16%    /mail
/dev/da0s1e    17G   3.8G    12G    25%    /usr
/dev/da0s1f   9.8G   9.0G  -3.0M   100%    /var
procfs        4.0K   4.0K     0B   100%    /proc
`````

## Apache Web 伺服器
### 版本
1.3

### 安裝路徑前綴
`/usr/local`

### 設定檔所在目錄
`〈安裝路徑前綴〉/etc‵

### 首頁網頁所在路徑
根據 `〈安裝路徑前綴〉/etc/apache/httpd.conf` Apache Web 伺服器設定檔

`````
#
# DocumentRoot: The directory out of which you will serve your
# documents. By default, all requests are taken from this directory, but
# symbolic links and aliases may be used to point to other locations.
#
#DocumentRoot "/usr/local/www/data"
DocumentRoot "/home/server/www"
`````
位於 `/home/server/www`

### 註冊程式所在路徑
似乎位於 `/root/www/cgi-bin` 但是不知道相關設定的位置（還是不需要？）

## 系統管理相關
### 切換為 root 身份妥善命令
`sudo -s -H`

## 網站托管服務相關
登入／更換密碼等功能程式位於 `/root/www/cgi-bin/*.pl`

## 疑問<br />Questions
### rsync daemon 的用途為何？
