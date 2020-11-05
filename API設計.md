編集履歴
+ Application for invitationでapply-id → applicant-id に文言修正
+ Modelを修正（11/4 23:10） by yuta-ike
+ MyInvitation Modelにcontentが抜けていたので追加(11/4 21:50) by yuta-ike
+ Invitation Modelにcontentが抜けていたので追加(11/3 22:16) by yuta-ike
---

# Models

## Invitation Model
```
{
  id: string, // invitation-id
  user_profile: UserProfile, // user's profile
  title: string,
  content: string,
  date: date,
  place: string,
  tag: [string?, string?, string?],
  created-at: date,
  status: "Default" | "Applied" | "Approved" | "Denied" //application status
}
```

## MyInvitation Model
```
{
  id: string, // invitation-id
  title: string,
  content: string,
  date: date,
  place: string,
  tag: [string?, string?, string?],
  created-at: Date,
  applicants: UserProfile[] // applications for this invitation
}
```

## User Model
Public information about a user.

```
{
  id: string, 
  email: string,
  password: string,
  profile: Profile,
}
```

## UserProfile Model

```
{
  id: string, // user id
  name: string,
  university: string,
  research: string,
  gender: string,
  age: int,
  position: string,
  self-introduction: string,
  birthday: date,
}
```

---

# フロント的に実装して欲しいAPI一覧
※ 全てのAPIリクエストのbodyに、`user_id`を加えて送ります

- [ ] Invitation一覧を取得する（レスポンスは`Invitation[]`）
- [ ] Invitationを作成する（リクエストで`title` `content` `date` `place` `tag`を送ります（tagは要素数3以下の文字列の配列））
- [ ] 自分が作ったInvitation一覧を取得する（レスポンスは`MyInvitation[]`）
- [ ] Invitationに応募するAPI（リクエストはinvitationのIDを送ります）
- [ ] （自分が作った）Invitationに応募してきた人を承認するAPI（リクエストはinvitationIdと、（応募してきた人の）userIdを送ります）
- [ ] （自分が作った）Invitationに応募してきた人を拒否するAPI（リクエストはinvitationIdと、（応募してきた人の）userIdを送ります）
- [ ] ユーザー情報を登録する/signUp（仕様はお任せします）
---

# API設計

## Authentication
|url|METHOD|params|return|description|
|:---|:---|:---|:---|:---|
|`/login` |GET|`{email: string, password: string}`|User Model|login(mock)|
|`/logout`|GET|`{email: string}`||logout(mock)|
|`/signup`|POST|`{email: string, password: string}`|User Model|registeration|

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

+ **GET** `/invitation`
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

+ **POST** `/invitation/{invitation-id}/{applicant-id}/approv|`: Approve application for my invitation. 

|params|type|
|:--|:--- |
|user-id|string|

+ **POST** `/invitation/{invitation-id}/{applicant-id}/deny`: Deny application for my invitation.

|params|type|
|:--|:--- |
|user-id|string|
