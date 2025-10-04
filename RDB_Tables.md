# テーブル

## トランザクション

## users（ユーザー）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
user_id | int | PK | ユーザーID
user_name | String |   | ユーザー名
email | String |   | メールアドレス
password | String |   | パスワード
is_deleted | Boolean |   | 削除フラグ（Boolean、デフォルトFALSE）
deleted_at | timestamp |   | 削除日時（Timestamp、NULL許可）
deleted_by | int |   | 削除実行者ID（Integer、NULL許可）
updated_at | timestamp |   | 更新日時
created_at | timestamp |   | 作成日時

## receipts（レシート）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
receipt_id | int | PK | レシートID
user_id | int | FK | ユーザーID
store_id | int | FK | 店舗ID
store_name | String |   | 店舗名（店舗名）
receipt_number | String |   | 領収書番号（領収書号）
purchase_date | datetime |   | 購入日時（購入日時）
total_amount | decimal |   | 合計金額（合計金額）
tax_amount | decimal |   | 税額（税額）
tax_rate | decimal |   | 税率（税率）
payment_method | String |   | 支払方法：クレジット、現金など
card_last4 | String |   | カード下4桁
image_url | String |   | レシート画像のURL
is_deleted | Boolean |   | 削除フラグ（Boolean、デフォルトFALSE）
deleted_at | timestamp |   | 削除日時（Timestamp、NULL許可）
deleted_by | int | FK | 削除実行者ID（Integer、NULL許可）
updated_at | timestamp |   | 更新日時
created_at | timestamp |   | 作成日時

## receipt_items（レシート詳細）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
item_id | int | PK | 明細ID
receipt_id | int | FK | レシートID
item_name | String |   | 商品名（商品名）
quantity | int |   | 数量（数量）
unit_price | datetime |   | 単価（単価）
amount | decimal |   | 金額（金額）
category_id | int | FK | カテゴリID
is_deleted | Boolean |   | 削除フラグ（Boolean、デフォルトFALSE）
deleted_at | timestamp |   | 削除日時（Timestamp、NULL許可）
deleted_by | int | FK | 削除実行者ID（Integer、NULL許可）
updated_at | timestamp |   | 更新日時
created_at | timestamp |   | 作成日時

## categories（カテゴリ）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
category_id | int | PK | カテゴリID
user_id | int | FK | 第三者ユーザー独自カテゴリも可能に
category_name | String |   | カテゴリ名（食費、交通費、日用品など）
parent_category_id | int | FK | 親カテゴリ：小カテゴリの階層化
is_system_default | datetime |   | システムデフォルト？
is_deleted | Boolean |   | 削除フラグ（Boolean、デフォルトFALSE）
deleted_at | timestamp |   | 削除日時（Timestamp、NULL許可）
deleted_by | int | FK | 削除実行者ID（Integer、NULL許可）
updated_at | timestamp |   | 更新日時
created_at | timestamp |   | 作成日時

## payment_methods（支払方法）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
payment_method_id | int | PK | 支払方法ID
user_id | int | FK | ユーザーID
method_type | String |   | 支払種別
card_name | String |   | カード名
card_last4 | datetime |   | カード下4桁
is_active | decimal |   | 有効フラグ
is_deleted | Boolean |   | 削除フラグ（Boolean、デフォルトFALSE）
deleted_at | timestamp |   | 削除日時（Timestamp、NULL許可）
deleted_by | int | FK | 削除実行者ID（Integer、NULL許可）
updated_at | timestamp |   | 更新日時
created_at | timestamp |   | 作成日時

## budgets（予算管理）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
budget_id | int | PK | 予算ID
user_id | int | FK | ユーザーID
category_id | int | FK | カテゴリID
year_month | String |   | 年月
budget_amount | datetime |   | 予算金額
is_deleted | Boolean |   | 削除フラグ（Boolean、デフォルトFALSE）
deleted_at | timestamp |   | 削除日時（Timestamp、NULL許可）
deleted_by | int | FK | 削除実行者ID（Integer、NULL許可）
updated_at | timestamp |   | 更新日時
created_at | timestamp |   | 作成日時

## households（世帯・家計簿グループ）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
household_id | int | PK | 世帯ID
household_name | String |   | 世帯名
created_by | int | FK | 作成者ID
created_at | int |   | 作成日時
updated_at | timestamp |   | 更新日時

## household_members（世帯メンバー）

カラム名 | データ型 | 制約 | 説明
-- | -- | -- | --
household_id | int | PK,FK | 世帯ID
user_id | int | PK,FK | ユーザーID
role | String |   | owner, member, viewer
joined_at | int |   | 参加日時
created_at | timestamp |   | 作成日時

