# categories
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|string|name|||
|text|description|||
|datetime|created_at|||
|datetime|updated_at|||
# category_songs
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|integer|category_id|||
|integer|song_id|||
|datetime|created_at|||
|datetime|updated_at|||
# category_user_types
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|integer|category_id|||
|integer|user_type_id|||
|datetime|created_at|||
|datetime|updated_at|||
# genders
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|string|name|||
|datetime|created_at|||
|datetime|updated_at|||
# generations
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|string|name|||
|integer|value|||
|datetime|created_at|||
|datetime|updated_at|||
# scores
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|integer|user_id|||
|integer|category_id|||
|integer|song_id|||
|datetime|created_at|||
|datetime|updated_at|||
# songs
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|string|title|||
|string|artist|||
|datetime|created_at|||
|datetime|updated_at|||
# user_types
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|integer|generation_id|||
|integer|gender_id|||
|datetime|created_at|||
|datetime|updated_at|||
# users
|型|変数名|サンプル値|備考|
|:---:|:---:|:---:|:---:|
|string|name|||
|string|email|||
|string|encrypted_password|||
|integer|user_type_id|||
|datetime|created_at|||
|datetime|updated_at|||