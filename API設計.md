編集履歴
+ MyInvitation Modelにcontentが抜けていたので追加(11/4 21:50) by yuta-ike
+ Invitation Modelにcontentが抜けていたので追加(11/3 22:16) by yuta-ike
---

# Models

## Invitation Model
```
{
  id: string, // invitation-id
  user: User, // user's profile
  content: string,
  date: string,
  place: string,
  tag: string[],
  created-at: Date,
  status: "Default" | "Applied" | "Approved" | "Denied" //application status
}
```

## MyInvitation Model
```
{
  id: string, // invitation-id
  content: string,
  date: string,
  place: string,
  tag: string[],
  created-at: Date,
  applicants: Application[] // applications for this invitation
}
```

## Application Model
Corresponding to each applicants.

```
{
  id: string, // application id
  profile: User, // applicants's profile,
}
```

## User Model
Public information about a user.

```
{
  id: string,
  name: ,
  university: string,
  research: string,
  gender: string,
  age: ,
  position: string,
  self-introduction: string,
  birthday: ,
}
```

---

# API設計

## Authentication
|url|METHOD|params|return|description|
|:---|:---|:---|:---|:---|
|`/login` |GET|`{email: string, password: string}`|`{user-id: string}`|login(mock)|
|`/logout`|GET|`{email: string}`||logout(mock)|
|`/signup`|POST|`{email: string, password: string}`||registeration|

## User
|URI|Method||
|---|---|---|
|/users|GET|ユーザ一覧取得|
|/users/{id}|GET|ユーザ取得|
|/users|POST|ユーザ作成|
|/users/{id}|DELETE|ユーザ削除|
|/users/{id}|PUT|ユーザ情報変更|

|params|type|
|:--|:--- |
|user-id|string|
|name|string|
|university|string|
|research|string|
|sex|string|
|age|number|
|position|string|
|self-introduction|string|
|birthday|date|


|params|type|description|
|:--|:--- |:---|
|user-id|string|APIを叩いているユーザーの`user-id`|

|return|type|
|:--|:--- |
|profile|Profile|

## Invitation
|URI|Method||
|---|---|---|
|/invitations|GET|募集一覧取得|
|/invitations/{id}|GET|募集取得|
|/invitations|POST|募集作成|
|/invitations/{id}|DELETE|募集削除|
|/invitations/{id}|PUT|募集情報変更|

|params|type|
|:--|:--- |
|user-id|string|

|return|type|
|:--|:--- |
|invitations|Invitation[]|

+ **GET** `/invitation/self`: Get all invitation I posted.

|params|type|
|:--|:--- |
|user-id|string|

|return|type|
|:--|:--- |
|invitations|MyInvitation[]|

+ **POST** `/invitation/create`: Post invitation.

|params|type|
|:--|:--- |
|user-id|string|
|content|string|
|date|string|
|place|string|
|tag|string[]|

## Application for invitation

+ **POST** `/invitation/{invitation-id}/apply`: Apply for invitation.

|params|type|
|:--|:--- |
|user-id|string|

+ **POST** `/invitation/{invitation-id}/{apply-id}/approv|`: Approve application for my invitation.

|params|type|
|:--|:--- |
|user-id|string|

+ **POST** `/invitation/{invitation-id}/{apply-id}/deny`: Deny application for my invitation.

|params|type|
|:--|:--- |
|user-id|string|
