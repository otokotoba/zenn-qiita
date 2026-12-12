---
title: Firebase SQL ConnectのSDK生成で_Data入力型がエラーになるときの対処法
tags:
  - Firebase
  - SQLConnect
  - GraphQL
private: false
updated_at: '2026-12-13T04:45:20+09:00'
id: 86702ed679a22da6db16
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 経緯

Firebase SQL Connectでは、テーブル定義に応じて`_insertMany`や`_upsertMany`といった一括処理用のミューテーションが自動生成されます。これらはローカル開発時のシードデータ投入のように、静的な配列リテラルを直接記述する用途では利用できましたが、以下のように`_Data`入力型の配列を変数として受け取り、動的に一括処理を行う方法は長らくサポートされていませんでした。


https://firebase.google.com/docs/sql-connect/data-seeding-bulk-operations


```graphql
mutation InsertMovies($data: [Movie_Data!]!) {
  movie_insertMany(data: $data)
}
```

この制限については、Stack OverflowやGitHubでも以前から議論されていました。


https://stackoverflow.com/questions/79178888/firebase-data-connect-insert-many



https://github.com/firebase/firebase-tools/issues/8970


その後、2026年5月7日にリリースされたFirebase CLI 15.17.0において、`_Data`入力型を変数として使うための`@allow`ディレクティブが追加されました。ただし、リリースノートにはAdmin SDKでのバッチミューテーションを有効化するものだと記載されており、自動生成SDKは`_Data`入力型にまだ対応していません。


https://firebase.google.com/support/release-notes/cli#version_15170_-_may_07_2026



https://firebase.google.com/docs/reference/sql-connect/gql/directive


実際に`_Data`入力型と`@allow`ディレクティブを使ったミューテーションに対して`firebase dataconnect:sdk:generate`を実行すると、以下のようにSDKの生成に失敗します。

:::note info

firebase-tools: 15.39.0
:::

```
Failed to generate SDKs:
[connector "default" javascriptSdk]: failed to generate sources:
input: BatchInsertMovies.data _Data input types are not yet supported by the generated SDKs: "Movie_Data"
input: BatchUpsertMovies.data _Data input types are not yet supported by the generated SDKs: "Movie_Data"
[connector "default" adminSdk]: failed to generate sources:
input: BatchInsertMovies.data _Data input types are not yet supported by the generated SDKs: "Movie_Data"
input: BatchUpsertMovies.data _Data input types are not yet supported by the generated SDKs: "Movie_Data"
```

## 対処法

現在の機能で動的な配列データの一括処理を行うには、Cloud Functionsなどのサーバーサイド環境を経由してAdmin SDKを使う必要があります。

### 一括処理用のメソッドを使う方法


https://firebase.google.com/docs/sql-connect/admin-sdk#bulk-data


Admin SDKには`insertMany`と`upsertMany`メソッドがあり、テーブル名とデータの配列を渡すだけで一括処理を手軽に実行できます。

### `executeGraphql`メソッドを使う方法


https://firebase.google.com/docs/sql-connect/admin-sdk#manage_data_with_executegraphql_methods


`_Data`入力型と`@allow`ディレクティブを使ったミューテーションをその場で定義し、実行することができます。`impersonate`オプションと`@auth`ディレクティブを組み合わせれば、認可チェックにも対応できます。
