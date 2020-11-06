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
|応募済み|GET|/api/applications/?applicant=1&status=applied/||
|自分の投稿|GET|/api/invitations/?author=1/||
|成立済み|GET|/api/invitations/?author=1&status=accepted/||
|成立済み|GET|/api/applications/?applicant=1&status=accepted/||
|募集登録|POST|/api/invitations/||
|募集更新|PUT|/api/invitations/1/||
|募集削除|DELETE|/api/invitations/1/delete/|募集に紐づけられた applications も削除します|
|応募する|POST|/api/invitations/1/apply/|invitations の方が良いと思う|
|応募キャンセル|PUT|/api/invitations/1/cancel/|applications の方が良い？|
|承認する|PUT|/api/invitations/1/accept/|applications の方が良い？|
|拒否する|PUT|/api/applications/1/deny/||

