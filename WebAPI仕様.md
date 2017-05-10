## 1. APIについて

### 1.1 共通リクエスト

- リクエストのヘッダには必ず `X-TodoApp-User-Token` キーの値をセットする(1.3参照)
- リクエストのヘッダの想定される`Content-Type`は `application/x-www-form-urlencoded`とする
- RESTFulのためHTTPメソッドにより処理が分岐される
- 各APIのパラメータはすべて必須とする

#### 1.1.1 URL例

```
https://(ドメイン)/(エンドポイント)/(URLパラメータ)
```

#### 1.1.2 リクエスト例 (curl)

```
curl -i \
-X POST \
-H "Content-Type: application/x-www-form-urlencoded; charset=utf-8" \
-H "Accept-Language: ja-US;q=1.0, en;q=0.9" \
-H "User-Agent: Todo-Assignment/1.0 (com.neroblu.ios.Todo-Assignment; build:1; iOS 10.3.0) Alamofire/4.4.0" \
-H "X-TodoApp-User-Token: 44tfp7zpccw0co08kg4gks4484sskcww" \
-H "Accept-Encoding: gzip;q=1.0, compress;q=0.5" \
-d "date=2017-04-30&is_completed=0&memo=&priority=3&title=NewTask" \
"https://(ドメイン)/tasks/"
```

### 1.2 共通レスポンス

- レスポンスは原則としてJSON形式で返却される
- 返却形式は原則として下記の通りのJSONエンティティで返却される

| キー |  型 | 説明 |
| -------  | :---: | --- |
| token | String | ユーザを認識するためのトークン文字列。 32文字の半角英数字で構成される|
| message | String | メッセージ。 成功時:"OK"、エラー時:エラーメッセージ|
| data | Object | 各APIのレスポンス内容 |

#### 1.2.1 レスポンス例

```json
// 成功時
{
    "message": "OK",
    "token": "lh30uttlhlwws0s4gk8wk8ksgocg804g",
    "data": {
        // any response
    }
}

// 失敗時
{
    "message": "期限は必須です",
    "token": "lh30uttlhlwws0s4gk8wk8ksgocg804g",
    "data": {
        // empty
    }
}
```
#### 1.2.2 成功時レスポンスのHTTPステータス

APIは成功時に以下のHTTPステータスを返却する

| ステータスコード | メッセージ | 説明 |
| -------  | --- | --- |
| 200 | OK | 処理が成功に行われた |
| 201 | Created | 新しくオブジェクトが生成された (POST時のみ) |

#### 1.2.3 失敗時レスポンスのHTTPステータス

APIはエラーの種別により以下のHTTPステータスを返却する

| ステータスコード | メッセージ | 説明 |
| -------  | --- | --- |
| 400 | Bad Request | リクエストに不正があったため処理できなかった |
| 401 | Unauthorized | 渡されたた「交換サイトコード」 と、「APIキー」では交換サイトを認証できなかった  |
| 404 | Not Found | 指定したエンドポイントが見つからない |
| 500 | Server Error | API側で何らかのエラーが発生した |


### 1.3 ユーザトークンについて

- 初回のAPIアクセス成功時以降、常にレスポンスにはサーバから発行される`トークン`が付与される
- トークンはアプリ内で保持し、次回以降はHTTPヘッダの`X-TodoApp-User-Token`キーに常に付与する
- サーバ側はそのトークンをもとに、ユーザ判別を行って適宜処理を行う

## 2. タスクAPI

### 2.1 共通

#### 2.1.1 エンドポイント

`/tasks`

#### 2.1.2 許可するHTTPメソッド

`GET`, `POST`, `PUT`, `DELETE`

### 2.2 GET

`GET` ユーザに紐付くすべてのタスクエンティティを配列で取得する

```
https://(ドメイン)/tasks/
```
#### 2.2.1 リクエストパラメータ

##### URLパラメータ

なし

##### フォームデータパラメータ

なし

#### 2.2.2 レスポンスデータ

以下の情報が配列として返却される

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| identifier | String | タスクを識別するための識別子文字列 |  |
|2| title | String | タスクのタイトル(タスク名) |  |
|3| date | String | タスクの期限 | YYYY-MM-DD形式 |
|4| priority | Int | 重要度 | 1〜4のいずれかの整数 |
|5| memo | String | メモ |  |

レスポンス例

```json
{
  "message": "OK",
  "token": "lh30uttlhlwws0s4gk8wk8ksgocg804g",
  "data": [
    {
      "identifier": "5tmqm6dur4kc4g0o80gwgogcs0cogwcs",
      "title": "牛乳を買う",
      "date": "2017-04-30",
      "priority": 1,
      "memo": ""
    },
    {
      "identifier": "1pp2ghq39z0g88g0k8scoc4ko84oc8co",
      "title": "書類をまとめる",
      "date": "2017-05-04",
      "priority": 2,
      "memo": "郵送することをわすれないこと"
    },
    {
      "identifier": "2gwf8b30mfuo4wk4cc8c4c8w44kwgggc",
      "title": "銀行に入金する",
      "date": "2017-04-30",
      "priority": 1,
      "memo": "50,000円 ゆうちょ銀行"
    },
    {
      "identifier": "6akaqbhhvvgg4ww84kgoc4cs0wcsokcg",
      "title": "家賃を払う",
      "date": "2017-04-30",
      "priority": 3,
      "memo": ""
    }
  ]
}
```

### 2.3 POST

`POST` 新しいタスクエンティティを追加する

```
https://(ドメイン)/tasks/
```
#### 2.3.1 リクエストパラメータ

##### URLパラメータ

なし

##### フォームデータパラメータ

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| title | String | タスクのタイトル(タスク名) | 128文字以内(空文字禁止) |
|2| date | String | タスクの期限 | YYYY-MM-DD形式 |
|3| priority | Int | 重要度 | 1〜4のいずれかの整数 |
|4| memo | String | メモ(空文字許可) |  |
|5| is_completed | Int | 完了したかどうか | 1:完了 0:未完了 |

#### 2.3.2 レスポンスデータ

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| identifier | String | タスクを識別するための識別子文字列 | 新しく生成される |

レスポンス例

```json
{
  "message": "OK",
  "token": "lh30uttlhlwws0s4gk8wk8ksgocg804g",
  "data": {
    "identifier": "5tmqm6dur4kc4g0o80gwgogcs0cogwcs",
  }
}
```

### 2.4 PUT

`PUT` 指定した識別子に紐付くタスクエンティティを情報を更新する

```
https://(ドメイン)/tasks/(identifer)
```
#### 2.4.1 リクエストパラメータ

##### URLパラメータ

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| identifier | String | タスクを識別するための識別子文字列 |  |

##### フォームデータパラメータ

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| title | String | タスクのタイトル(タスク名) | 128文字以内(空文字禁止) |
|2| date | String | タスクの期限 | YYYY-MM-DD形式 |
|3| priority | Int | 重要度 | 1〜4のいずれかの整数 |
|4| memo | String | メモ(空文字許可) |  |
|5| is_completed | Int | 完了したかどうか | 1:完了 0:未完了 |

#### 2.4.2 レスポンスデータ

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| identifier | String | タスクを識別するための識別子文字列 |  |

レスポンス例

```json
{
  "message": "OK",
  "token": "lh30uttlhlwws0s4gk8wk8ksgocg804g",
  "data": {
    "identifier": "5tmqm6dur4kc4g0o80gwgogcs0cogwcs",
  }
}
```

#### 2.4.3 留意点

- 指定した識別子のタスクエンティティがサーバ側にない場合は`404 NotFound`を返す

### 2.5 DELETE

`DELETE` 指定した識別子に紐付くタスクエンティティ(複数指定可能)を削除する

```
https://(ドメイン)/tasks/(identifier),(identifier),(identifier)...
```
#### 2.5.1 リクエストパラメータ

##### URLパラメータ

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| identifier | String | タスクを識別するための識別子文字列 | (複数指定可能。2.5.3留意点を参照) |

##### フォームデータパラメータ

なし

#### 2.5.2 レスポンスデータ

削除を行ったタスクエンティティの識別子の配列が返却される

|No.|キー|型|説明|備考|
|:---:|-------|:---:|---|---|
|1| deleted_identifiers | String[] | タスクを識別するための識別子文字列の配列 |  |

レスポンス例

```json
{
  "message": "OK",
  "token": "lh30uttlhlwws0s4gk8wk8ksgocg804g",
  "data": {
    "deleted_identifiers": [
      "5tmqm6dur4kc4g0o80gwgogcs0cogwcs",
      "1pp2ghq39z0g88g0k8scoc4ko84oc8co",
      "2gwf8b30mfuo4wk4cc8c4c8w44kwgggc",
    ]
  }
}
```
#### 2.5.3 留意点

- 複数指定時は `,` で識別子を区切って指定する
