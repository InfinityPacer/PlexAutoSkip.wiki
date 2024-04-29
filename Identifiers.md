## RatingKeys
RatingKeys 是您的 Plex 图书馆特有的，不可转移的，并且如果图书馆被删除，它们偶尔会变更。

[在哪里找到 RatingKeys](https://github.com/InfinityPacer/PlexAutoSkip/wiki/ratingKeys)

## GUIDs
GUIDs 更具普遍性和持久性，它们使用 IMDB/TMDB/TVDB 及季节/集数编号，并最终由软件解析为您的 RatingKey。这是为 PlexAutoSkip 创建的半定制解决方案。

格式如下：
```
format://id.season.episode
```

例如整个《Bob's Burgers》系列：
```
tmdb://32726
```

《Bob's Burgers》第4季：
```
tmdb://32726.4
```

《Bob's Burgers》第4季第21集：
```
tmdb://32726.4.21
```

## 自动转换
如果您已经定义了一个 custom.json 文件并希望在 RatingKeys 和 GUIDs 之间转换，您可以在 `main.py` 上使用以下命令行参数：

- `-g` 将所有内容转换为 GUIDs
- `-rk` 将所有内容转换为 RatingKeys

```
python main.py -g
```