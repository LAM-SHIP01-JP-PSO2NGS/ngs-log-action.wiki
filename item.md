## 取得アイテム集計機能を使いたい => `count`/`show_item_counts`/`reset_item_counts`

version 1.3.0 以降では取得アイテム集計機能を使用できるようになりました。

### アイテムログの表示・集計

`target = "Item"` で `[[if]]` の対象をチャットではなくアイテム関連のログに絞ります。その上で `action` の `show` でアイテムのログを表示、 `count` で集計するように設定できます。表示だけ、集計だけの設定もできます。

```toml
[[if]]
# 対象をアイテム取得系のログに設定します(Itemを設定するとチャットログには反応しなくなります)
target = "Item"
action = {show = true, count = true}
```

### アイテムに対する音反応や他のアクションについて

チャットログの場合の `[[if]]` と同様に `keywords` や `names` で追加の絞り込みを行う事もできます。特定のアイテムのみ集計したい場合などは条件を追加して `show` や `count` を設定して下さい。もちろん対象がアイテムの場合も音を鳴らしたり、チャットログの場合と同様のアクションも設定できます。

```toml
# ↓「重要かもしれないレアアイテム」を入手したら音を鳴らす設定
[[if]]
target = "Item"
action = {sound = "C:/Windows/Media/tada.wav"}
keywords = ["ストラーガ", "フォーシスカタナ", "ヴィアルトボウ", "ソール", "キーパ", "ギガス", "Ⅲ", "Sign"]
names = ["L,A.M.", "L,A.M.Ⅱ", "L,A.M.Ⅲ"]
```

### 集計結果の表示

```toml
# ↓自分が /la ippuku ロビアクを使う（ログに流す）と、集計結果を表示します。
[[if]]
action = {show_item_counts = true}
keywords = ["/la ippuku", "#result"]
names = ["L,A.M.", "L,A.M.Ⅱ", "L,A.M.Ⅲ"]
```

`show_item_counts` アクションを設定するとアイテムの集計結果を表示できます。↑の設定例では自分のキャラクターがロビアク `ippuku` を使うか `#result` と発言するとそれまでの取得アイテムの集計結果を表示↓する設定となります。

![image](https://user-images.githubusercontent.com/87113349/130222295-bba21d2c-3883-4b97-b5c5-64aaac392b46.png)

### 集計のリセット

遊びの区切りなどで集計をリスタートしたい場合には `reset_item_counts` アクションを設定します。 `show_item_counts` と同時に設定した場合は結果を表示してからリセットとなります。

```toml
# ↓自分が /la sivapose1 ロビアクを使う（ログに流す）と、
# 集計結果を表示(show_item_counts)し、集計状態をリセット(reset_item_result)します。
# もちろん、ロビアクではなく ##集計おわり## のようなログをキーワードに設定もできます。
[[if]]
action = {show_item_counts = true, reset_item_counts = true}
keywords = ["/la sivapose1", "#reset"]
names = ["L,A.M.", "L,A.M.Ⅱ", "L,A.M.Ⅲ"]
```

### 取得アイテムが一定数ごとにアクションをさせる

`item_counts` による絞り込み設定を行うと、「集計中のアイテムが指定個数取得できる都度」という絞り込み条件の `[[if]]` を設定できます。

```toml
# 指定のアイテムが一定数集計される都度、集計結果を表示しつつ、音を鳴らす設定
[[if]]
# item_counts の条件を満たしたら取得アイテム集計を表示しつつ音を鳴らす
action = { show_item_counts = true, sound = "C:/Windows/Media/tada.wav" }
# メセタを 1k 取得ごと、
# エアルノート各種を20個取得ごと、
# 何かしらのカプセルのⅢを5個取得ごと、アクションさせる設定
item_counts = [ { keywords = ["Meseta"], every = 1000 },
                { keywords = ["C/エアルノート"], every = 20 },
                { regex = "C/.*Ⅲ", every = 5 }
              ]
```
