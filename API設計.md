## API設計

### Authentication
|url|METHOD|params|description|
|:---|:---|:---|:---|
|`/login` |GET|`{userid: string, password: string}`|ログイン|
|`/logout`|GET|`{userid: string}`|ログアウト|
|`/signup`|POST|`{userid: string, password: string}`|登録|

### User
+ **POST** `/user/create`: User registration.

|params|type|
|:--|:--- |
|id|string|
|name|string|
|university|string|
|research|string|
|sex|string|
|age|number|
|position|string|
|self-introduction|string|
|birthday|date|

### Invitation
+ **GET** `/invitation`: Get all posted invitation.

|return|type|
|:--|:--- |
|invitations|Invitation[]|

+ **POST** `/invitation/:invitation-id/apply`: Apply for invitation.

|params|type|
|:--|:--- |
|user-id|string|


+ **POST** `/invitation/create`: Post invitation.

|params|type|
|:--|:--- |
|user-id|string|
|content|string|
|date|string|
|place|string|
|tag|string[]|


