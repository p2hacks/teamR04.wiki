# 対象issue
[JSONの形式を決める #31](https://github.com/p2hacks/teamR04/issues/31)
# 画像
![Json形式のメモ](https://user-images.githubusercontent.com/49768768/70369432-99d63900-18fc-11ea-9f45-034a2a8a25e6.png)
   
※画像内のAppは"id"などであるが、本当は"ids"などである。
# RasPiからのKeyと型
| Key | 型 |
|:---|:---:|
|id |int[] |
|latitude |float[] | 
|longitude |float[] |

# 例
```
{
    "id_list": [
        1,
        2
    ],
    "locations": {
        "latitude_list": [
            41.8418174,
            41.7969778
        ],
        "longitude_list": [
            140.7669687,
            140.7547704
        ]
    }
}
```

# アクセスするUrl
| Url | 動作 |
|:---|:---:|
|url/get_json |要求されるすべてのJSONデータを返す |
