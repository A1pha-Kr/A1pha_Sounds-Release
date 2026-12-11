# A1pha Sounds

Discord のボイスチャンネルで、登録した音源をボタンで再生するサウンドボードです。
## Bot の仕様

Bot を招待した Discord サーバーごとに、音源、設定、お気に入り、再生履歴を管理します。スラッシュコマンドはサーバー内で使えます。

### サウンドボードと再生

- **個人用ボード**は `/board open` で開きます。自分だけに表示され、全音源、お気に入り、名前の部分一致による検索結果を確認できます。一覧は 1 ページに最大 10 件を表示します。音源を選ぶと、ID、長さ、音量と操作ボタンが表示されます。
- **共通ボード**は `/board install` でテキストチャンネルに設置します。定番音源を最大 3 件、定番枠を除いた人気音源を最大 3 件表示します。人気は日本時間の当日 0 時までの 7 日間の再生回数で決まり、Bot の起動時と毎日 0 時にボードが更新されます。
- ボイスチャンネルに入って **再生** を押すと、Bot がそのチャンネルに接続します。接続先は 1 サーバーにつき 1 チャンネルです。同じチャンネルで複数人が再生すると音が重なり、同じ人が別の音を再生するとその人の音が切り替わります。
- **自分の音を停止** は操作した人の音だけを止めます。ボイスチャンネルを退出した人の音も停止し、最後の利用者が退出すると Bot は切断します。

### スラッシュコマンド

| コマンド | 操作 | 実行できる人 |
| --- | --- | --- |
| `/ping` | Bot の応答を確認します。 | メンバー |
| `/board open` | 自分だけに見えるサウンドボードを開きます。 | メンバー |
| `/board install` | 実行したチャンネルを共通ボードの設置先にします。 | Bot オーナー、サーバー管理者 |
| `/board pin` | `slot` に 1〜3、`id` に音源 ID を指定して定番枠に設定します。`id` を省略するとその枠を解除します。 | Bot オーナー、サーバー管理者 |
| `/board duration` | 現在の長さ上限と設定可能な最大値を表示します。`seconds` を指定すると長さ上限を変更します。 | 確認はメンバー、変更は Bot オーナーまたはサーバー管理者 |
| `/board quota` | 音源の使用量と保存容量の上限を表示します。対象サーバーでは `megabytes` を指定して上限を変更できます。 | 確認はメンバー、変更は Bot オーナーまたはサーバー管理者 |
| `/sound add` | `name` と添付ファイル `file` で音源を登録します。切り出しには `start` と `end` を指定します。 | メンバー |
| `/sound search` | `name` に名前の一部を指定し、音源を検索します。 | メンバー |
| `/sound delete` | `id` で指定した音源の削除確認画面を開きます。 | 音源の投稿者、Bot オーナー、サーバー管理者 |

サーバー管理者は Discord の「管理者」または「サーバーを管理」権限を持つメンバーです。アプリをチームで所有している場合は、チームオーナーが Bot オーナーとして扱われます。音源の名前と音量を変更できるのは、削除と同じく投稿者、Bot オーナー、サーバー管理者です。お気に入りはメンバーごとに保存されます。

### 音源の登録と制限

ボードの **音源を追加** または `/sound add` から、Discord に音声ファイルを 1 件添付して登録します。開始と終了を指定すると、切り出した音の MP3 試聴が自分だけに表示されます。試聴画面では範囲の修正、登録、キャンセルができます。試聴の有効期限は 10 分です。開始と終了を空欄にするとファイル全体を登録します。

| 項目 | 仕様 |
| --- | --- |
| 対応形式 | MP3、WAV、OGG、M4A |
| 添付サイズ | 25 MB まで（25,000,000 バイト） |
| 表示名 | 1〜50 文字 |
| 切り出し | 秒数または `分:秒` 形式。`32.250` や `00:32.250` のようにミリ秒まで指定できます。 |
| 長さ | 既定は 30 秒。通常は 1〜30 秒、`登録と再生に適用され、短く設定すると次回の再生は上限までで終了します。 |
| 音量 | 音源ごとに 1〜200% の整数。既定は 100% で、変更は次の再生から反映されます。 |
| 保存容量 | サーバーごとに既定 1 GB（1,000,000,000 バイト）。現在の使用量を下回る値には変更できません。 |

保存容量は変換後の PCM 音声で計算します。音源は 48 kHz、16 bit、ステレオで保存し、1 秒あたり 192,000 バイトを使用します。

## 1. Discord Bot の作成と招待

1. Discord Developer Portal で **New Application** を選び、Bot の名前を入力して作成します。[Discord Developer Portal](https://discord.com/developers/applications)
2. 作成したアプリの **Bot** ページで **Reset Token** を選び、初回セットアップに入力する Bot トークンを控えます。[Discord 公式の Bot 作成ガイド](https://docs.discord.com/developers/quick-start/getting-started)
3. **Installation** で **Guild Install** を有効にし、**Install Link** を **Discord Provided Link** に設定します。**Default Install Settings** の **Guild Install** に `bot` と `applications.commands` を追加します。
4. Bot の権限として **View Channels**、**Send Messages**、**Read Message History**、**Attach Files**、**Connect**、**Speak** を追加し、変更を保存します。
5. **Install Link** をブラウザーで開き、**Add to server** で自分が「サーバーを管理」できるサーバーを選んで認証します。
6. Discord アプリの **ユーザー設定 → 詳細設定** で **開発者モード** を有効にします。Bot を追加したサーバーのアイコンを右クリックし、**サーバー ID をコピー** を選びます。[Discord 公式のサーバー ID 確認手順](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID)

## 2. EXE の起動と初回セットアップ

1. `A1pha_Sounds.exe` を書き込みできるフォルダーに置いて起動します。
2. コンソールの案内に従い、Bot トークンと、Bot を追加したサーバーの ID を入力します。トークンの入力は画面に表示されません。
3. EXE と同じフォルダーの `.env` に `DISCORD_BOT_TOKEN` と `DISCORD_GUILD_ID` が保存され、SQLite データベースを準備してから Bot が起動します。セットアップは環境変数に設定済みの値も使えます。次回起動時は保存済みの設定が読み込まれます。

既存の `.env` は EXE の隣に置いて使えます。保存済みのトークンを Discord が拒否した場合は、コンソールで新しいトークンを入力すると `.env` が更新されます。

| 設定名 | 必須 | 用途 |
| --- | --- | --- |
| `DISCORD_BOT_TOKEN` | はい | Discord Developer Portal で取得する Bot トークンです。 |
| `DISCORD_GUILD_ID` | はい | Bot を追加したサーバーの ID です。起動時にそのサーバーの DB を準備し、テスト用コマンドの登録先としても使います。 |
| `SOUNDBOARD_HOME_GUILD_ID` | いいえ | 長さ上限を最大 60 秒まで設定でき、保存容量も変更できるサーバーの ID です。 |
| `SOUNDBOARD_DATA` | いいえ | SQLite と一時ファイルの保存先を絶対パスで指定します。既定は `%LOCALAPPDATA%\DiscordSoundboard` です。 |

Bot に接続せず設定と DB の準備だけを行う場合は、PowerShell で実行します。

~~~powershell
.\A1pha_Sounds.exe --setup
~~~

## 3. Discord での動作確認

1. サーバーで Bot がオンラインになったら、`/ping` を実行して応答を確認します。
2. ボイスチャンネルに入り、`/board open` でサウンドボードを開きます。**音源を追加** から短い MP3 または WAV を登録し、音源を選んで再生します。
3. 共通のサウンドボードを置く場合は、Bot オーナーまたはサーバー管理者が設置先で `/board install` を実行します。

Bot はプログラムを起動している間に使えます。PowerShell から起動した Bot は `Ctrl+C` で終了できます。

## ソースから配布用 EXE を作成する

Windows x64 用の .NET 10 SDK と FFmpeg を用意します。FFmpeg は `libmp3lame` を含む静的ビルドを展開し、`bin`、`LICENSE`、`README.txt` があるフォルダーを `FfmpegRoot` に指定します。[.NET 10 のダウンロード](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) · [FFmpeg のダウンロード](https://ffmpeg.org/download.html#build-windows)

`A1pha_Sounds.sln` があるフォルダーから実行します。成果物は `artifacts\win-x64\A1pha_Sounds.exe` に生成されます。

~~~powershell
$ffmpegRoot = 'C:\tools\ffmpeg'
dotnet publish .\src\A1pha_Sounds\A1pha_Sounds.csproj -c Release `
    -p:WindowsSingleFile=true "-p:FfmpegRoot=$ffmpegRoot" -o .\artifacts\win-x64
~~~

## 開発用の起動

ソースから直接起動する場合は、`ffmpeg.exe` と `ffprobe.exe` が入っている `bin` フォルダーを `Path` に追加します。開発時の `.env` は起動時の作業フォルダーに保存されます。

~~~powershell
dotnet build .\A1pha_Sounds.sln -c Release
Set-Location .\src\A1pha_Sounds
dotnet run -c Release --no-build
~~~

Visual Studio で起動する場合は、`A1pha_Sounds.sln` を開き、スタートアップ プロジェクトに `A1pha_Sounds` を選んで実行します。プロジェクト内の `.env` が使われます。

## 起動に困ったとき

- **トークンやサーバー ID のエラーが出る**。`.env` の `DISCORD_BOT_TOKEN` と `DISCORD_GUILD_ID` を確認します。
- **スラッシュコマンドが見つからない**。Bot が対象のサーバーでオンラインになっていることと、招待時の `applications.commands` を確認します。初回はコマンドの登録が反映されるまで少し待ちます。
- **開発用の起動で音源を登録できない**。Bot を起動する PowerShell で `ffmpeg -version` と `ffprobe -version` を実行し、両方が使えることを確認します。
- **ボイスチャンネルで再生できない**。対象チャンネルで Bot にチャンネルの表示、接続、発言の権限があるか確認します。

## データの保存先

音源、サーバーの設定、共通ボードの設置先、定番枠、お気に入り、再生履歴は、既定で `%LOCALAPPDATA%\DiscordSoundboard\guilds\<サーバーID>\soundboard-ef.db` に保存されます。`DISCORD_GUILD_ID` で指定したサーバーの DB は起動時に用意され、ほかのサーバーの DB は最初に使うときに作成されます。旧形式の共通 DB がある場合は、起動時にサーバー別 DB へ移行します。

同梱する音声関連 DLL の詳細は、配布物に含まれる説明とライセンスを参照してください。[Discord.Net DAVE 修正の説明](third_party/discord-net-dave/README.md) · [libdave のライセンス](src/A1pha_Sounds/native/win_x64/libdave-licenses/libdave.txt)
