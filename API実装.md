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
|応募キャンセル|PUT|/api/invitations/{inv_id}/cancel/|applications の方が良い？|
|承認する|PUT|/api/invitations/{inv_id}/accept/|applications の方が良い？|
|拒否する|PUT|/api/applications/{app_id}/deny/||

