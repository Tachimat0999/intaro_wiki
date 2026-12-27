# 表の設定 wiki

U字磁石の大冒険の表（CSV）を、GitHub から毎回読んで見せるページ。
このリポジトリにはページ（index.html）だけがあり、表のデータは入っていない。
表は非公開リポジトリから、各端末に保存したトークン（読み取り専用）で読む。

- 公開：GitHub Pages（Settings → Pages → Branch: main / root）
- 手元で確かめる：Tables/ と files.json を同じ場所に置いて localhost で開くと、そのファイルを読む
- sim.html：敵・武器・主人公のバランスシミュレーター（wiki と同じ接続の設定で、GitHub の表を毎回読む）
- play/：ゲームを遊ぶ。ページだけを置き、ゲームのビルド（非公開リポジトリの webgl-play ブランチ）と最新の表を、同じトークンで読む。トークンがない人はゲームも表も読めない。表をプッシュすればビルドし直さずに入る。ビルドの差し替えはゲームのリポジトリの tools/publish_play_build.sh（ここにはビルドを置かない）。始めるときに「ふつうに遊ぶ」か「全開放で遊ぶ」（全部開いた状態＋デバッグの命令。記録は別）を選ぶ
  - ホーム画面に追加して遊べる（play/manifest.webmanifest と icon-*.png）。アドレスバーなしで開く。保存場所は Safari と別なので、最初に1回だけトークンを入れ直す。記録は「外部セーブ」で移す
- sound.html：サウンドテスト（ゲームの Resources/Audio/BGM の曲を bgm_titles.csv の並びで鳴らす。イントロのあとにループをつなげる。読んだ曲は端末に覚える）
- build.html：ビルド管理。スマホから Mac に「いつものビルド」や上げ直しを頼み、経過を見る。逆輸入の候補（ゲームの docs/作業の記録.md から Mac が読む）を見て、行き先を選んで Mac の Claude に始めさせることもできる。Mac の見張り役（ゲームのリポジトリの tools/build_remote.py）と、非公開リポジトリ build_remote の2つの枝（request＝依頼、status＝経過）でやり取りする。トークンは表を読む物とは別で、build_remote だけに書ける物を端末ごとに保存する
