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

### ウィンドウの位置

特別な設定をしていない Windows をお使いの場合、 NGS Log Action の .exe を実行すると、 `cmd` という Windows標準搭載のコンソールなウィンドウが出てきて、そこで NGS Log Action が動作し始めます。デフォルトのままだと起動する都度ウィンドウの位置が変わったりして不便です。

![image](https://user-images.githubusercontent.com/87113349/130211896-26099b88-b18b-42d7-b51f-6e25200ab401.png)

1. ウィンドウの左上の小さくアプリのアイコンが表示されている部分をクリックすると↑のようにメニューが出てきます。
2. 「プロパティー」を選びます。
3. 「レイアウト」タブの「ウィンドウの位置」で画面の左上からの座標を決め打ちで起動する設定にできます。（「システム設定を使う」のチェックボックスはOFFにします。）

![image](https://user-images.githubusercontent.com/87113349/130212268-0d3c214b-ada5-4483-a332-655110c7a244.png)

ほかに同じ画面で「ウィンドウのサイズ」も設定できます。ここの「幅」と「高さ」は文字単位です。「80文字×30文字の大きさ」のように数値を設定します。

### 文字の大きさ・フォント

1. ↑の「ウィンドウの位置」と同様に `cmd` の「プロパティー」を選び、
2. 「フォント」タブの「サイズ」や「フォント」である程度調整できます。

![image](https://user-images.githubusercontent.com/87113349/130212670-3147893f-2795-4d7d-9060-8dcbd98d8683.png)

ちなみに、ここで選べるフォントは Windows にインストールされているフォントに比べてかなり少ないかもしれません。また、どのフォントを選んでも半角文字と全角文字が混ざる場合に横方向の桁数がずれてしまうかもしれません。

どうしてもキレイに横の桁を揃えたい！という方は [Windows Terminal](https://www.microsoft.com/ja-jp/p/windows-terminal/9n0dx20hk701) を使うと手っ取り早くお好みの半角と全角が桁ずれしないフォントのウィンドウで NGS Log Action を実行できます。↓は右側が通常の `cmd` で左側が `Windows Terminal` で [Anonymous Pro B](https://fonts.google.com/specimen/Anonymous+Pro) というフォントを設定している状態の動作例です。

![image](https://user-images.githubusercontent.com/87113349/130213777-b07c8cdd-578f-4fd4-a2d0-052f24819ace.png)

`Windows Terminal` を使うと [Myrica M](https://myrica.estable.jp/) でも横方向の全角と半角による桁ずれが起こりません↓。

![image](https://user-images.githubusercontent.com/87113349/130214736-11c39984-78ab-4c2a-9d17-aa585ece5ada.png)

`Windows Terminal` で NGS Log Action を使用したい場合は、↓のような設定を `Windows Terminal` の設定に記述すると使用できるようになります。（`%USERPROFILE%\\my-app-folder` など書いているあたりは実際には各自の環境で NGS Log Action をインストールしたディレクトリーを設定して下さい。）もし、他に `Windows Terminal` の用途が無い場合はデフォルトでこのプロファイルが起動する設定も併せて行うと便利かもしれません。

```json
    {
     "name": "NGS Log Action",
     "commandline": "%USERPROFILE%\\my-app-folder\\ngs-log-action\\ngs-log-action.exe",
     "startingDirectory" : "%USERPROFILE%\\my-app-folder\\ngs-log-action",
     "fontFace": "Myrica M",
     "fontSize": 16
    }
```

`Windows Terminal` の設定について詳しくは [ASCII.jp - 正式版が登場したWindows Terminalをカスタマイズする](https://ascii.jp/elem/000/004/016/4016188/) など眺めるとよいかもしれません。