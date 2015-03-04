会員管理っぽいアプリ
----

## 概要

ユーザーの登録と更新、削除が出来る。

### 画面一覧と機能

 1. 顧客一覧
    + 顧客の一覧と検索(filter)
    + 顧客の削除
 1. 顧客登録
    + 新しい顧客を登録できる
      + 顧客名
      + 所属国
 1. 顧客更新
    + 既存の顧客を変更できる
      + 顧客名
      + 所属国


### API仕様

#### メンバー一覧取得

```
GET    /api/members
POST   /api/members
PUT    /api/members/:id
DELETE /api/members/:id
```

|  ID | 説明 |
|------------|---|
| id | 顧客ID |
| name | 顧客名 |
| register | 登録日 |
| update | 更新日 |
| country | 所属国コード |

#### 国コード一覧取得

```
GET    /api/countrys
```

|  ID | 説明 |
|------------|---|
| name | 国名 |
| code | 国コード |