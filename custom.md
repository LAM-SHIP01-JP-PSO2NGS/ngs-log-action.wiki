## 色や時刻の表示形式など表示を自分好みにカスタマイズしたい

### 色

```toml
[global]
color_public = 15
color_party = 14
color_guild = 172
color_group = 41
color_reply = 13
color_item = 227
color_system = 8
```

白チャット、パーティーチャット、チームチャット、グループチャット、返信チャット、アイテムのログ、 NGS Log Action のシステムログ、それぞれの色を ANSI256 というカラーパレットの規格のカラーコードから自由に選んで変更できます。ANSI256の色見本とコード（番号）は、

+ https://en.wikipedia.org/wiki/ANSI_escape_code#8-bit
+ https://github.com/junegunn/ansi256#reference-chart

あたりを眺めながら決めるとよいです。

ちなみに、`[global]` は設定ファイルに1つだけ書ける「アプリ全体の動作に関わる設定」を書くおまじないです。`[[if]]`のときは二重括弧で囲みましたが、それは `[[if]]` は複数のそれぞれ異なる条件とアクションの設定を書いてよいので、その `[[if]]` は複数ある可能性もありますよーと示すためのお約束だと思って下さい。 `[global]` のカッコは1重でOKです。

### 時刻の表示形式

```toml
[global]
datetime_format = "%T"
```

年月日時分秒などなどお好みの時刻表示形式を作れます。`%T` だとお手軽に HH:mm:ss の短い形式にできます。他の形式は https://docs.rs/chrono/0.4.19/chrono/format/strftime/index.html を参考にどうぞ！

### 複数行の表示形式

ver.1.4.0以降はデフォルトで複数行のチャットログの表示は次のように行頭の桁揃えが有効です。

![image](https://user-images.githubusercontent.com/87113349/132069254-0484842b-bb00-4bad-a483-f94ed4813dd1.png)

表示上の読みやすさよりもコピペの面倒を無くしたい場合など、複数行のチャットログの2行目以降を1行目に桁揃えしない動作にしたい場合は `[global]` に次のように設定を追記します:

```toml
[global]
pretty_multiline = false
```

↑の設定を行うと↓のように表示されます:

![image](https://user-images.githubusercontent.com/87113349/130336634-4604347e-387b-49d0-8a03-1d4bcc557459.png)

※関連 Issue ⇨ [複数行のログの改行後に行頭から詰めて表示するのではなく1行目の先頭に2行目以降も行頭をあわせる機能・設定が欲しい #7](https://github.com/LAM-SHIP01-JP-PSO2NGS/ngs-log-action/issues/7)
