# GET
| Url | 動作 | 実装 |
|:---|:---:|:---:|
|サーバ用IP/get_json |要求されるすべてのJSONデータを返す |　済　|
|サーバ用IP/valus |すべて落とす | 未 |
|ハード用IP/set_info|RasPiのJSONデータを返す | 済 |
|ハード用IP/ |疎通確認 | 未 |

# POST
| Url | 動作 |　実装　|
|:---|:---:|:---:|
|サーバ用IP/down |落としたいidをPOSTで落ちる | 未 |

# 対象issue
[JSONの形式を決める #31](https://github.com/p2hacks/teamR04/issues/31)
# 画像
![Json形式のメモ](https://user-images.githubusercontent.com/49768768/70369432-99d63900-18fc-11ea-9f45-034a2a8a25e6.png)
   
※画像内のAppは"id"などであるが、本当は"ids"などである。
# RasPiからのKeyと型
| Key | 型 |
|:---|:---:|
|id |int |
|latitude |float | 
|longitude |float |

# 例
```
[
    {
        "id": 1,
        "latitude": 41.8418174,
        "longitude": 140.7669687
    },
    {
        "id": 2,
        "latitude": 41.7969778,
        "longitude": 140.7547704
    }
]
```
