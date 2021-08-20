## キーワードでURLで提供されるサービスのGET/POSTリクエストを叩きたい => `get`/`post`

get または post アクションで Web API を叩くこともできちゃいます。

```toml
action = {get = "https://example.com/my-get-api/?body={body}&name={name}"}
```

get アクション場合は叩く URL に対して流れたチャットログの、本文を{body}、名前を{name}、
チャンネルを{channel}、日時を{datetime}をそれぞれ代名詞として埋め込めます。

post アクションの場合は、URLはシンプルな記述のみですが、 HTTP Request Header の
`ngs-log-action-name`, `ngs-log-action-channel`, `ngs-log-action-datetime` として
流れたログの情報をAPIへ伝えられます。会話文本体は HTTP Request Body として投げつけます。

```toml
action = {post = "https://example.com/my-post-api/"}
```

この機能を使うと Discord の Bot に PSO2NGS のチャットを転送したりもできます。

![bot](https://github.com/LAM-SHIP01-JP-PSO2NGS/ngs-log-action/blob/main/README.assets/ss2.png)