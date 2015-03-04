会員管理っぽいアプリ
----

## 概要

コーヒー豆在庫の登録と更新、削除が出来る。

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

#### 豆在庫一覧取得

```
GET    /api/beans
POST   /api/beans
PUT    /api/beans/:id
DELETE /api/beans/:id
```

|  ID | 説明 |
|------------|---|
| id | 豆ID |
| brand | 銘柄 |
| amount | 数量 |
| importDate | 輸入日 |
| region | 産地 |

#### 産地コード一覧取得

```
GET    /api/regions
```

|  ID | 説明 |
|------------|---|
| name | 国名 |
| id | 国コード |