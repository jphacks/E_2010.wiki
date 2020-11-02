# Models

## Invitation Model
```
{
  id: string, // invitation-id
  user: User, // user's profile
  date: string,
  place: string,
  tag: string[],
  created-at: Date
}
```

## MyInvitation Model
```
{
  id: string, // invitation-id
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
  email: ,
  name: ,
  password: ,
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

## Profile
+ **POST** `/profile/register`: User registration.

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

+ **GET** `/profile/{user-id}`: Show user's profile.(この`user-id`はプロフィールを見たいユーザーの`user-id`)

|params|type|description|
|:--|:--- |:---|
|user-id|string|APIを叩いているユーザーの`user-id`|

|return|type|
|:--|:--- |
|profile|Profile|

## Invitation
+ **GET** `/invitation`: Get all posted invitation.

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

+ **POST** `/invitation/{invitation-id}/{apply-id}/apply`: Approve application for my invitation.

|params|type|
|:--|:--- |
|user-id|string|

+ **POST** `/invitation/{invitation-id}/{apply-id}/deny`: Deny application for my invitation.

|params|type|
|:--|:--- |
|user-id|string|

