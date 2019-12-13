■件数確認
```
MEMCHOST=旧サーバー; printf "lru_crawler metadump all\n" | nc $MEMCHOST 11211  | wc -l
```

■データdumpする
```
https://github.com/memcached/memcached/blob/master/scripts/memcached-tool
memcacheバージョンによって、END返却しない場合あります、なのでlimit指定します
```
```
perl -w  memcached-tool 旧サーバー:11211 dump (行数-1) > dump.txt
```



■新memcahceサーバーに入れる
```
MEMCHOST=新サーバー; cat dump.txt  | nc $MEMCHOST 11211  
```

■確認１（旧）：件数確認

```
MEMCHOST=旧サーバー; printf "lru_crawler metadump all\n" | nc $MEMCHOST 11211 　|wc -l
```

■確認２（新）: 件数確認

```
MEMCHOST=新サーバー; printf "lru_crawler metadump all\n" | nc $MEMCHOST 11211  | wc -l
```
