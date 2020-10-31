## API設計


### 認証
|url|METHOD|params|description|
|:---|:---|:---|:---|
|`/login` |GET|`{userid: string, password: string}`|ログイン|
|`/logout`|GET|`{userid: string}`|ログアウト|
|`/signup`|POST|`{userid: string, password: string}`|登録|

### ユーザー
+ `/user/create`
|key|type|
|:--|:--- |
|id|string|
|name|string|
|university|string|
|research|string|
|||


### 募集