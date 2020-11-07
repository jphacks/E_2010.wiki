# API実装
実装ベースのドキュメントをこちらにお願いします。

実装済みのAPIの 
1. エンドポイント 
2. リクエストパラメータ 
3. レスポンス 

を記載してください


## 画面と API URL の関係

|画面|method|URL|備考|
|---|---|---|---|
|一覧|GET|/api/invitations/||
|応募済み|GET|/api/applications/?applicant={my_id}&status=applied/||
|自分の投稿|GET|/api/invitations/?author={my_id}/||
|成立済み|GET|/api/invitations/?author={my_id}&status=accepted/||
|成立済み|GET|/api/applications/?applicant={my_id}&status=accepted/||
|募集登録|POST|/api/invitations/||
|募集更新|PUT|/api/invitations/{inv_id}/||
|募集削除|DELETE|/api/invitations/{inv_id}/delete/|募集に紐づけられた applications も削除します|
|応募する|POST|/api/invitations/{inv_id}/apply/|invitations の方が良いと思う|
|応募キャンセル|PUT|/api/applications/{inv_id}/cancel/|同じ invitation の応募者が 0 人なら status=seeking にします|
|承認する|PUT|/api/applications/{inv_id}/accept/|承認されたとき他の application は削除する？|
|拒否する|PUT|/api/applications/{app_id}/deny/||
|email から ユーザID|GET|/api/users/?email={email}||

- ※ Request は全て `application/json`

### 一覧: `GET /api/invitations/`
- Request
```
なし
```
- Response
```
[
    {
        "id": 3,
        "author": {
            "id": 2,
            "email": "yousuke260298@i.softbank.jp",
            "name": "ayada",
            "university": "kobe",
            "research": "lan",
            "gender": "male",
            "age": 22,
            "position": "院生",
            "self_introduction": "hello",
            "birthday": "2020-11-09"
        },
        "title": "party",
        "content": "Let's party!",
        "date": "2020-12-12",
        "place": "karaoke",
        "created_at": "2020-11-06T21:38:06.743640+09:00",
        "tags": "party",
        "status": "accepted"
    },
    {
        "id": 4,
        "author": {
            "id": 2,
        ...
]
```

### 応募済み: `GET /api/applications/?applicant={my_id}&status=applied/`
- Request
```
なし
```
- Response
```
[
    {
        "id": 7,
        "invitation": {
            "id": 3,
            "author": {
                "id": 2,
                "email": "yousuke260298@i.softbank.jp",
                "name": "ayada",
                "university": "kobe",
                "research": "lan",
                "gender": "male",
                "age": 22,
                "position": "院生",
                "self_introduction": "hello",
                "birthday": "2020-11-09"
            },
            "title": "party",
            "content": "Let's party!",
            "date": "2020-12-12",
            "place": "karaoke",
            "created_at": "2020-11-06T21:38:06.743640+09:00",
            "tags": "party",
            "status": "accepted"
        },
        "applicant": 1,
        "status": "applied"
    },
    ...
]
```

### 自分の投稿: `GET /api/invitations/?author={my_id}/`
- Request
```
なし
```
- Response
```
一覧と同じ
```

### 成立済み: `GET /api/invitations/?author={my_id}&status=accepted/`
- Request
```
なし
```
- Response
```
一覧と同じ
```

### 成立済み: `GET /api/applications/?applicant={my_id}&status=accepted/`
- Request
```
なし
```
- Response
```
応募済みと同じ
```

### 募集登録: `POST /api/invitations/`
- Request
```
user_id required	
title required	
content	
date required	
place required	
tags
```
- Response
```
一覧と同じ
```

### 募集更新: `PUT /api/invitations/{inv_id}/`
- Request
```
募集登録と同じ
```
- Response
```
一覧と同じ
```

### 募集削除: `DELETE /api/invitations/{inv_id}/delete/`
- Request
```
なし
```
- Response
```
"deleted!"
```

### 応募する: `POST /api/invitations/{inv_id}/apply/`
- Request
```
user_id required
```
- Response
```
"applied!"
```
### 応募キャンセル: `PUT /api/applications/{inv_id}/cancel/`
- Request
```
なし
```
- Response
```
"canceled!"
```

### 承認する: `PUT /api/applications/{inv_id}/accept/`
- Request
```
applicant_id required
```
- Response
```
"accepted!"
```

### 拒否する: `PUT /api/applications/{app_id}/deny/`
- Request
```
なし
```
- Response
```
"denied!"
```

### email から ユーザID: `GET /api/users/?email={email}`
- Request
```
なし
```
- Response
```
[
  {
    "id": 2,
    "email": "{email}",
    "name": "ayada",
    "university": "kobe",
    "research": "lan",
    "gender": "male",
    "age": 22,
    "position": "院生",
    "self_introduction": "hello",
    "birthday": "2020-11-09"
  }
]
```