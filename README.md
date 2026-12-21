# 表の設定 wiki

U字磁石の大冒険の表（CSV）を、GitHub から毎回読んで見せるページ。
このリポジトリにはページ（index.html）だけがあり、表のデータは入っていない。
表は非公開リポジトリから、各端末に保存したトークン（読み取り専用）で読む。

- 公開：GitHub Pages（Settings → Pages → Branch: main / root）
- 手元で確かめる：Tables/ と files.json を同じ場所に置いて localhost で開くと、そのファイルを読む
- sim.html：敵・武器・主人公のバランスシミュレーター（wiki と同じ接続の設定で、GitHub の表を毎回読む）
- play/：ゲームを遊ぶ。ページだけを置き、ゲームのビルド（非公開リポジトリの webgl-play ブランチ）と最新の表を、同じトークンで読む。トークンがない人はゲームも表も読めない。表をプッシュすればビルドし直さずに入る。ビルドの差し替えはゲームのリポジトリの tools/publish_play_build.sh（ここにはビルドを置かない）
- sound.html：サウンドテスト（ゲームの Resources/Audio/BGM の曲を bgm_titles.csv の並びで鳴らす。イントロのあとにループをつなげる。読んだ曲は端末に覚える）
