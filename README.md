# minase-lishogi-bot

中将棋エンジン[minase](https://github.com/stepney141/minase)を、オンライン対局サイトlishogiのBotアカウントとして動かすための配備一式である。
minase本体はUSIエンジンとして呼ばれる側であり、lishogiの知識を持たない。
lishogiのBot APIとUSIの仲介は、隣の`../lishogi-bot`に置いたPython製ブリッジ[stepney141/lishogi-bot](https://github.com/stepney141/lishogi-bot)を使う。
これは[nhamil/lishogi-bot](https://github.com/nhamil/lishogi-bot)のコミットdb18bd2（2026年3月14日）にponderと通信対局の修正を加えたフォークである。
nhamil版は[TheYoBots/Lishogi-Bot](https://github.com/TheYoBots/Lishogi-Bot)のコミット17c16bc（2024年10月26日）のフォークであり、lishogi側のAPI変更への追従（後述）を含む。

## 構成

ローカルのLishogi-Bot、crates.ioで公開されたminase、およびminaseの評価ネットを1つのDockerイメージにまとめ、運用機ではそのイメージを認証トークンと資源上限を与えて起動する。
minaseは3.0.0から評価ネットを実行ファイルに埋め込まず、外部のファイルから読むので、イメージにはネットのファイルも置く。

| ファイル | 役割 |
|---|---|
| `Dockerfile` | 2段階ビルド。第1段階はrust:1.98でcrates.ioから版を固定した`minase`をビルドする。第2段階はpython:3.11-slimへLishogi-Botのソースと依存パッケージ、minaseのバイナリ、起動ラッパー、およびHugging Face Hubから取得した評価ネットを置く。コンテナは非rootユーザーで動き、そのuidとgidはビルド時に`.env`から受け取る。 |
| `compose.yml` | ビルドと起動の定義。`additional_contexts`でローカルの`../lishogi-bot`を渡し、Lishogi-Botは未コミットの変更も含めて取り込む。ログは`logs/lishogi-bot.log`と`logs/games/`に出る。 |
| `.env.example` | `.env`の雛形。認証トークン、コンテナの資源上限、およびコンテナのユーザーのuidとgidを置く。 |
| `minase-lishogi` | `--protocol usi`を固定してminaseを起動するシェルスクリプト。 |
| `config.yml` | Lishogi-Botの設定。コンテナへ読み取り専用でマウントする。 |
| `ponder_check.py` | lishogiへ接続せずに、イメージの中でLishogi-Botの関数を呼んで先読み（ponder）の通信を確かめるスクリプト（後述）。 |
| `test_correspondence.py` | 挑戦の受諾、通信対局の時間管理、切断と再接続を、APIとエンジンの入出力を模擬して検証する。 |
| `test_streams.py` | 無応答時のタイムアウト、対局への再接続、終局後の先読み停止と処理枠の解放、重複起動の防止を検証する。 |
| `correspondence_check.py` | 通信対局の対局ループで実際のminaseを600秒の予算で動かし、合法手を返すことを確かめる。 |

`minase-lishogi`が必要なのは、Lishogi-Botの`engine_options`が使えないためである。
`engine_options`を与えるとLishogi-Botは起動コマンドを引数つきのリストのまま`shell=True`で`Popen`に渡すので、引数はシェルの位置引数になってエンジンへ届かず、`--protocol`を欠いたminaseは直ちに終了する（`engine_wrapper.py`の`create_engine`、`engine_ctrl/usi.py`の`open_process`）。

TheYoBots版ではなくnhamil版を土台にするのは、lishogiが2025年11月7日のコミットee46131で挑戦JSONから`speed`を削ったためである。
TheYoBots版の17c16bcは`model.py`の`Challenge.__init__`で`speed`を必須として読むので、挑戦を受け取った瞬間に`KeyError`で主ループが落ちる。
落ちた後も子プロセスがイベントストリームへ再接続し続けるためコンテナは動いたままになり、lishogi上ではBotがオンラインに見えるのに挑戦に応答しない。
nhamil版のコミットe0a3169は、`speed`が無いときに削られる前のlishogiと同じ規則で`timeControl`から求める。
通常対局では推定総秒数を持ち時間＋60×加算＋25×秒読み回数×秒読み秒数とし、60秒未満をultraBullet、300秒未満をbullet、600秒未満をblitz、1,500秒未満をrapid、それ以上をclassicalとする（scalashogiのコミット0cad44cの`Speed.byTime`と`Clock.Config.estimateTotalSeconds`と同じ境界）。
通信対局の挑戦は`timeControl.type`で判定する。
この規則により、`config.yml`の`time_controls`は従来どおりblitz、rapid、classicalの名前で指定できる。
nhamil版は17c16bcに対してこのほか、秒読みが0でないときの下限`min_nonzero_byoyomi`、挑戦者の許可リストと拒否リスト（`allow_list`、`block_list`、`bot_allow_list`、`bot_block_list`）、および京都将棋の指し手をリストで受ける修正を加えている。
いずれも設定を省略すれば無効であり、`config.yml`では使っていない。

stepney141版は、ponderの2つの修正（コミット1cbfcb9と201af8a）、後述する通信対局への対応、投了の対応（コミット7568380）、初期局面の手番の修正（コミット366e9cb）、および対局ごとのログファイル（コミット748612c）を加えている。
nhamil版はStandard以外の変則で、先読みの`go ponder`に自分の着手と予想手を含まない局面を渡す。
StandardとCheckshogi以外では予想手との照合もnull手との比較になり、`ponderhit`が成立しない。
修正後は、自分の着手と予想手を加えた手順を渡し、エンジンへ送る記法の最終手と予想手を照合する。
コミット201af8aは、先読みの開始時に残り時間へ秒読みを足さないようにする。
lishogiの時計は、持ち時間が尽きた後は1手ごとに残り時間を秒読みの長さへ戻すので、サーバが知らせる残り時間には秒読みが含まれている。
修正前は、足した秒読みを`go`の送信部が引き直して打ち消し合い、秒読みの消化中の`go ponder`が、実際には残っていない持ち時間を`btime`または`wtime`として送っていた。
修正後は通常の`go`と同じ規約になり、秒読みの消化中は残り時間0と秒読みを送る。
コミット7568380は、エンジンが`bestmove resign`を返したときに、それを着手として送る代わりに対局APIの投了を呼び、先読みを始めない。
上流は`bestmove`の2語目をそのまま着手として送るので、修正前はminaseの投了が着手の送信失敗になった。
外れた先読みの結果は従来どおり捨てるので、その経路の`bestmove resign`は投了にならない（`test_resign.py`）。
コミット366e9cbは、StandardとCheckshogi以外の変則で、手番を初期SFENの手番から数え始めるようにする。
上流の`setup_board`は、これらの変則では空の盤にnull手を積んで手番を数えるので、着手0の局面を常に先手番とみなす。
2026年10月3日の対局`yCbfKMbm`では、挑戦者が後手番から始まる中将棋の局面を指定し、後手のminaseは自分の手番に探索を始めず、対局は着手のないまま中止された。
修正後は初期SFENの手番が`w`なら後手番から数えるので、後手から始まる局面でもminaseが初手を指す（`test_setup_board.py`）。
駒の配置を変えた局面は、修正前から初期SFENのままエンジンへ渡している。
コミット748612cは、各対局のログを`--game-log-dir`が指すディレクトリの`<対局ID>.log`へ書き、`--logfile`のファイルにはBot全体の行だけを残す（`test_game_log.py`）。
上流はすべての対局の行を`--logfile`の1つのファイルへ書く。ログの配置と分ける理由は手順1に記す。

## 前提

- Docker（Compose v2を含む）が必要である。ビルド時にcrates.ioからminaseを、Hugging Face Hubから評価ネットを取得するので、ビルド機はネットワークに出られる必要がある。
- イメージは運用機でビルドする。minaseは`-C target-cpu=native`でビルドするため、生成されたバイナリはビルド機のCPUが持つ命令拡張を使い、それを持たないCPUでは不正命令で停止しうる。別の機械でビルドしたイメージを運用機へ持ち込まない。
- 通信対局の修正を含むLishogi-Botのソースを`../lishogi-bot`に置く。DockerfileはPythonのソースと`engine_ctrl`、依存パッケージの一覧だけを取り込み、そのリポジトリの設定ファイルは取り込まない。
- `bot:play`スコープの認証トークン。対局履歴のない新規アカウントで発行する。昇格は取り消せず、一度でも対局したアカウントは昇格できない。

## 手順

1. `.env.example`を`.env`へ複製し、トークンを`LISHOGI_BOT_TOKEN`に書く。`.env`はGit管理の対象外である。
   `MINASE_LISHOGI_BOT_UID`と`MINASE_LISHOGI_BOT_GID`には運用するユーザーの`id -u`と`id -g`の値を書き、`mkdir logs`でログの置き場を作る。
   コンテナはこのuidとgidでログを書くので、ログはホストのユーザーの所有になる。
   Bot全体のログは`logs/lishogi-bot.log`に、各対局のログは`logs/games/<対局ID>.log`に出る。
   前者にはイベントストリームの受信、挑戦の受諾と拒否、処理枠の割当てと解放、および対局処理の異常終了が入り、後者にはその対局の局面の更新、エンジンとの送受信、および着手の送信が入る。
   対局ごとに分けるのは、エンジンとの送受信の行が対局IDを持たないためである。1つのファイルに同時に進む2局の行が混ざると、`go`の引数や探索の出力がどちらの対局のものかを確かめられない。
   通信対局は再接続のたびに同じファイルへ追記する。`logs/games/`はBotが作る。
   `logs/`が無いと起動は失敗する。Dockerに作らせるとroot所有になり、コンテナから書けないためである。`logs/`はGit管理の対象外である。

2. 初回だけ、Botを起動せずにアカウントを昇格する。Lishogi-Botの`-u`は昇格後にそのまま挑戦の待受へ進むので使わず、同じAPIを直接呼ぶ。応答が`{"ok":true}`であることを確かめる。

   ```console
   curl -X POST https://lishogi.org/api/bot/account/upgrade -H "Authorization: Bearer $LISHOGI_BOT_TOKEN"
   ```

3. `Dockerfile`の`cargo install`が指定する版のminaseをビルドして起動し、挑戦の待受に入ったことと認証エラーがないことをログで確かめる。同じアカウントのBotを2つ起動しない。

   ```console
   docker compose up --build -d
   docker compose logs -f
   ```

4. 運用の開始と終了、minaseの版とLishogi-Botのコミット、および受け付けた対局条件を記録する。Lishogi-Botは`git -C ../lishogi-bot rev-parse HEAD`と`git -C ../lishogi-bot diff`でビルドしたソースを記録する。Botのプロフィールにはエンジン名、リポジトリの所在、および運用中の版を記す。

minaseの版は`Dockerfile`の`cargo install minase --version`の1か所だけで指定する。
2026年11月24日に、2.6.0から3.0.0へ上げた。
2026年11月25日に、3.0.1へ上げた。3.0.1は、3.0.0までP型と呼んでいた入力特徴集合をA型と改め、A型の名前のネットだけを読むので、ネットも同じ日に変換したファイルへ替えた。
同じ日に、3.1.0へ上げた。3.1.0は、探索と時間管理の係数をこのネットに合わせてSPSAで調整し直したものであり、ネットは替えていない。
2026年11月28日に、3.1.1へ上げた。3.1.1は、固定の仕事量での探索の結果を変えずに探索を速くしたものであり、ネットは替えていない。
2026年12月10日に、3.3.0へ上げた。3.2.0と3.3.0は、ブラウザ向けの経路とPV-MCTSの変更だけを含み、Botが使うαβ探索と評価は変えていないので、ネットは替えていない。
2026年12月13日に、3.4.0へ上げた。3.4.0は、詰み探索（`go mate`）を加えたものであり、Botが使うαβ探索と評価は変えていないので、ネットは替えていない。
2026年12月19日に、3.7.0へ上げた。3.7.0は、A型の直接出力形式（`DSA1`）の推論に対応し、通常探索の係数83項目と時間配分の係数17項目を2.6.0の値へ戻したものである。あわせて、これらの係数と対になるこの形式のネットへ替えた。
評価ネットは`Dockerfile`の`ADD`の1か所だけで指定する。
`ADD`は、Hugging Face Hubのモデルリポジトリ[stepney141/minase-nets](https://huggingface.co/stepney141/minase-nets)の固定したリビジョンからファイルを取得し、ファイル全体のSHA-256が指定と一致することを確かめてからイメージの`/opt/minase/eval.nnue`に置く。一致しなければビルドは失敗する。
いまのネットは`nnue/a/minase-nnue-direct_a_128-lishogi-20261215-546d2085.nnue`である。未成の龍馬の序中盤の補正量を全升でそろえたA型の直接出力形式のネットであり、lishogiの規則セットで学習、補正、および対局検証を行った（minaseの`docs/guides/evaluation-nnue.md`）。
エンジンを更新するときはcrates.ioに公開された新しい版を`--version`に、ネットを更新するときは新しいリビジョン、パス、およびSHA-256を`ADD`に書き、`docker compose up --build -d`を再実行する。
minaseは読み込んだネットのSHA-256を`isready`の応答の前に`info string network_sha256 <SHA-256>`として出すので、各対局のログでネットを確かめられる。
指定を変えなければ、再ビルドしてもDockerのキャッシュにある同じバイナリとネットが使われる。取得またはビルドに失敗した場合は更新を失敗として扱う。
運用機のCPUを替えたときは、`target-cpu=native`の結果を作り直すため、`docker compose build --no-cache`で再ビルドする。
Lishogi-Botのコードを変更した場合も再ビルドする。
設定ファイルだけの変更は、イメージの再ビルドを要せず、`docker compose up -d --no-build --force-recreate`で反映する。
`.env`のCPU数は`config.yml`の`Threads`に同時対局数を掛けた値にし、メモリ上限は`USI_Hash`に同時対局数を掛けた値より大きくする。

## 設定ファイル

認証トークンは`config.yml`に書かず、環境変数で上書きする。
Lishogi-Botは`token`の項目自体を必須とするので、設定ファイルには占位文字列を置いてある。
`Threads`、`USI_Hash`、受け付ける時間制御の範囲は運用パラメータであり、運用機に合わせて変える。

- `engine.name`はラッパー`minase-lishogi`を指す。`engine_options`は使わない。
- 規則セットと評価ネットは、`usi_options`の`RuleSet`と`EvalFile`で渡す。minase 3.0.0以降は起動引数`--rules`を持たず、どちらにも既定値がないので、片方でも未設定のまま`isready`を受けるとエラーを出して終了する。Lishogi-Botは`usi_options`の各項目を`isready`より前に`setoption`で送る。
- minaseは詰まされる読みが出た局面で`bestmove resign`を返す（USIオプション`ResignValue`、既定20000、minaseの`docs/plans/usi-resignation.md`）。`config.yml`では値を上書きせず既定値のまま使う。
- 通常対局では`engine.ponder`を有効にし、通信対局では`correspondence.ponder`を無効にする。minaseは`bestmove`に予想手を付け、`go ponder`と`ponderhit`に対応する（minaseの`docs/plans/ponder.md`）。先読みの間も`Threads`の数だけCPUを使うので、コンテナのCPU数は「`Threads`×同時対局数」を下回らないようにする。
- `go_commands`は与えない。深さやノード数の上書きは時間管理を無効にする。
- `move_overhead`は1,900ミリ秒を明示する。雛形の値と、項目を省略したときのコード上の既定値（1,000ミリ秒）が異なるためである。
- 同時対局数（`challenge.concurrency`）は2にする。Lishogi-Botは対局ごとにエンジンのプロセスを1つ起動するので、`Threads`と`USI_Hash`は1局あたりの値である。コンテナのCPU数とメモリ上限を2局分にしておけば、対局どうしが探索スレッドと置換表を奪い合うことはない。
- 超早指し（ultraBullet、bullet）は受け付けず、blitz、rapid、classicalと通信対局を受け付ける。
- 公開は非レート対局（`modes: [casual]`）から始め、異常0件を確認してから`rated`を加える。

## 通信対局

通信対局では初手から1手600秒（10分）を思考時間の上限とし、相手の手番では先読みしない。
minase 2.6.0以降は、`go movetime`の探索で、予測による早期の停止をせず原則として指定時間まで探索し、打ち切った反復で読み終えた手が直前の最善手を上回ればその手を指す（minaseの`docs/adr/search-movetime-only-limits-to-the-deadline-and-play-partial-results.md`）。
通信対局は探索中も着手後の待機中も処理枠を占有するので、2つの枠がともに通信対局に使われていると、通常対局の挑戦はどちらかの枠が空くまで受諾されない。着手後の待機は150秒続く。
残り時間が少ないときは、残り時間から通信の余裕と処理の経過時間を引いた値まで思考時間を短縮する。
その値が0以下なら、エンジンには最小の1ミリ秒を指定する。
対局上の期限は挑戦者が指定する1手あたり1、2、3、5、7、10、14日であり、ボットの思考時間とは別である。
`max_base`と`min_base`は通常対局の受諾条件であり、通信対局の日数を制限しない。

着手後は相手の応手を150秒待ち、応手がなければ接続を閉じてエンジンを終了する。
ボットは600秒ごとに、処理枠に空きがあれば待機中の対局へ再接続する。
序盤の30秒自動中断は通常対局だけに適用するため、通信対局では相手がすぐに指さなくても中断しない。
再起動時もイベントストリームに届く進行中の対局を開き、対局ストリームの時計の有無で通常対局と通信対局を判定する。

この判定には`perf`を使わない。
中将棋では通信対局でも`perf`が中将棋を示すため、挑戦の`timeControl.type`と対局ストリームの`clock`を使う（[挑戦の出力形式](https://github.com/WandererXII/lishogi/blob/master/modules/challenge/src/main/JsonView.scala)、[対局ストリームの出力形式](https://github.com/WandererXII/lishogi/blob/master/modules/bot/src/main/BotJsonView.scala)）。

修正後のイメージをビルドし、次の2つの検証を行う。
前者は受諾条件、思考時間、序盤の待機、切断後と再起動後の再開、終局時の解放を検証する。
後者は実際のminaseを起動し、初手に`go movetime 600000`を送り、合法手が返ることを確認する。
いずれも認証トークンを渡さず、ネットワークを無効にして実行する。

```console
docker compose build
docker run --rm --network none \
  -v ./config.yml:/opt/lishogi-bot/config.yml:ro \
  -v ./test_correspondence.py:/opt/lishogi-bot/test_correspondence.py:ro \
  --entrypoint python3 minase-lishogi-bot-bot \
  -m pytest -q -p no:cacheprovider test_correspondence.py
docker run --rm --network none --cpus 4 \
  -v ./config.yml:/opt/lishogi-bot/config.yml:ro \
  -v ./correspondence_check.py:/opt/lishogi-bot/correspondence_check.py:ro \
  --entrypoint python3 minase-lishogi-bot-bot correspondence_check.py
```

## 通信停止からの復旧

イベントと対局のストリームには、接続に10秒、無受信に30秒のタイムアウトを設定する。
受信が途絶えた場合は警告を記録し、イベントストリームへ再接続する。
対局ストリームは切断のたびに再接続し、最新局面から処理を再開する。
lishogiは対局ストリームの接続ごとに、局面と対局の状態を含む`gameFull`を最初に送り、対局が終了していればその直後にストリームを閉じる（[GameStateStream.scala](https://github.com/WandererXII/lishogi/blob/master/modules/bot/src/main/GameStateStream.scala)）。
そのため、切断中に終局した対局では、再接続で受け取った状態から終局を検知し、エンジンを停止して処理枠を解放する。
存在しない対局には404が返るので、再接続をやめて処理枠を解放する。
lishogiはイベントストリームの接続時に、進行中の対局を最大100局まで`gameStart`として送り直す（[GameRepo.scala](https://github.com/WandererXII/lishogi/blob/master/modules/game/src/main/GameRepo.scala)の`urgentPovsUnsorted`）。
そのため、Botを再起動すると進行中の対局を再開できる。
再接続時に同じ対局の開始通知を受けても、処理中の対局は重複起動しない。

2026年9月22日の障害では、サーバーからの受信が日本時間15:42ごろに途絶え、対局`1z3YZqtK`が時間切れで終了した後も先読みが残っていた。
修正前はストリームの受信待ちに時間制限がなく、終局後もエンジンが動き続ける状態を検知できなかった。
ログの`correspondence_ping`は内部の定期通知であり、lishogiとの接続が生きている証拠にはならない。
`test_streams.py`はローカルのHTTPサーバーから送信を止めてこの待ち状態を再現し、模擬した対局状態で復旧と終了処理を検証する。

```console
docker run --rm --network none \
  -v ./config.yml:/opt/lishogi-bot/config.yml:ro \
  -v ./test_correspondence.py:/opt/lishogi-bot/test_correspondence.py:ro \
  -v ./test_streams.py:/opt/lishogi-bot/test_streams.py:ro \
  --entrypoint python3 minase-lishogi-bot-bot \
  -m pytest -q -W error -p no:cacheprovider test_streams.py test_correspondence.py test_ponder.py test_resign.py test_setup_board.py test_game_log.py
```

2026年11月には、通信対局`Y1Eow088`、`wp2qKEQE`、`eNlu7Se0`、`qYPUhfAr`の4局が、Botが指さないまま時間切れで負けた。
当時の版（コミットfd77b01）は、切断後に対局が続いているかを、進行中の対局一覧`/api/account/playing`に載っているかで判断していた。
この一覧は優先度順に並べた先頭だけを返し、件数は既定で9件、指定しても最大50件である（[Account.scala](https://github.com/WandererXII/lishogi/blob/master/app/controllers/Account.scala)の`doNowPlaying`）。
通信対局が10局以上ある状態で回線が一時的に切れると、一覧から漏れた対局を終了したものとみなして処理対象から外し、それ以降は再接続しなかった。
後の3局を外した11月13日の照合では、一覧がちょうど9件を返し、3局はどれもその中に無かった。
コミット9657330で一覧との照合をやめ、対局が終わったかどうかを対局ストリームが返す状態だけで判断するようにした。

## 通常対局の時計の換算と注意

Lishogi-Botは、自分の手番で`go`を送る前に、残り時間から`move_overhead`と受信からの経過時間を引いて0で切り上げ、さらに秒読みと加算を引いて0で切り上げた値を`btime`または`wtime`に入れる。
秒読みと加算は別に`byoyomi`、`binc`、`winc`として送り、秒読みの回数（periods）は送らない。
各対局の最初の1手だけは固定の`movetime 1000`で探索する。

持ち時間が残っている間は、minaseが受け取る残り時間は実際より少なく、安全側に働く。
持ち時間が秒読み以下になると`btime`は0に切り上げられ、`move_overhead`の減算は効かない。
minase 2.2.0以降は秒読みから`ByoyomiMargin`を引いた時刻まで探索するので、サーバへの送信遅延に使える余裕はこのオプションの値だけである。
`config.yml`では3,000ミリ秒にしている。
当初の600ミリ秒は、Bot側の処理時間の最大12ミリ秒にlishogiまでの通信の見込み500ミリ秒を加えた推定値だった（minaseの`docs/plans/archived/byoyomi-time-usage.md`）。
2026年10月8日から10日までに秒読み60秒の上限まで考えた213手のうち10手が時間切れになったため、2026年10月10日に値を改めた。
ログ全体の25,799手で`bestmove`から着手の`POST`の応答までの時間を測ると、0.6秒超が796手、2秒超が57手、3秒超が10手だった。
公開運用では各対局のログから`go`の引数、`bestmove`の時刻、および着手送信の時刻を取り出し、lishogi側の時計と突き合わせて端到端の最小の余裕を記録する。
余裕が不足する場合は`move_overhead`を増やして対処せず、`ByoyomiMargin`を上げる。

## 先読みの通信の確認

`ponder_check.py`は、lishogiへ接続せずに、配備と同じイメージの中でLishogi-Botの関数（`play_midgame_move`、`start_pondering`、`get_pondering_result`、および終局時の停止）を対局ループと同じ順に呼び、エンジンとの送受信を確かめる。
確かめる内容は、`go ponder`の局面が自分の着手と予想手を含むこと、`ponderhit`または`stop`より前に`bestmove`が届かないこと、的中で`ponderhit`だけが送られること、外れで`stop`の後に`bestmove`が1回だけ届いて通常の`go`へ進めること、秒読みの消化中の`go ponder`が残り時間0と秒読みを送り、的中後の思考が秒読みに収まること、および先読み中の終局で`position`、`stop`、`quit`の後にエンジンが終了することである。
Lishogi-Botのコード、minase、または`config.yml`の`ponder`を変えたときに、イメージをビルドしてから次のコマンドで実行し、最後に`ALL CHECKS PASSED`が出ることを確かめる。
スクリプトの実行には認証トークンを使わず、運用中のコンテナにも触れない。

```console
docker compose build
docker run --rm --cpus 8 \
  -v ./config.yml:/opt/lishogi-bot/config.yml:ro \
  -v ./ponder_check.py:/opt/lishogi-bot/ponder_check.py:ro \
  --entrypoint python3 minase-lishogi-bot-bot ponder_check.py
```

## 事後照合

受諾した全対局を母数として、完走した対局をlishogi APIから取得し、minaseの規則セット`lishogi`で再生して各手の受理と終局裁定の一致を確かめる。
取得は`/api/games/user/<Bot名>?perfType=chushogi&moves=true`で行う。
Lishogi-Botのログからは、`position`の拒否、`bestmove`の欠落、エンジンプロセスの異常終了と残存、および時間切れ負けの件数を数え、いずれも0件であることを要する。
完走しなかった対局は、無活動による中断、相手の切断、Lishogi-Botの通信例外、および対局ストリームの終了に理由を分け、minase側に起因するものが0件であることを確かめる。

## 未確認事項

lishogiがBotへの挑戦で途中局面からの開始を許すかどうかは未確認である。
Lishogi-Botは途中局面の`initialSfen`をそのままminaseへ渡す一方、自分の手番判定には着手数だけを使うため、後手番から始まる局面では両者の手番判定が食い違う。
許される場合は先手番開始と後手番開始の両方を試し、後手番開始で正しく動かなければ、その開始形の挑戦を受け付けない運用を定める。

## 参考

- minaseの設計書 `docs/plans/lishogi-bot.md`（反復規則R1のlishogiとの整合、および完了条件）。
- minaseの `docs/protocols/usi-lishogi.md`（USIのlishogi系拡張とLishogi-Botの対局進行の調査記録）。
