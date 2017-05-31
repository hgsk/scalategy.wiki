# meta

- ゲーム外のツールを提供する
  - マルチプロセス・マルチウィンドウ
    - LWJGL3で対応 http://www.badlogicgames.com/wordpress/?p=3870
    - MetaはApplicationAdapterを提供。Dev側で管理
  - ゲーム内に描画できるウィジェットを提供する
    - VisUI
       - JavaFXは使わない
       - 全てlibGDX描画にすることでゲームの中でも外でも再利用できるように
    - 全てのツールにアクセスできるメニュー
      - VisUI https://github.com/kotcrab/vis-editor/wiki/PopupMenu-and-MenuBar
      - OS非依存
      - libgdx依存じゃないツールは別プロセスで起動（`外部ツール`）
      - markupできる gdx-lml https://github.com/czyzby/gdx-lml

  - ツール
    - Spriteエディタ（2D, UI）
      - overlap2d検討中
    - Animationエディタ(2D)
      - 既成プロジェクトなし。データ形式は一般的なものにしたい
    - Terrainエディタ(3D)
      - mundus検討中
        - libGDXベースなので内部ツールに組み込めそう？
- UndoSystem
  - EditorでIntentを作成 -> Diff生成 -> TransactionにまとめてGameにCommitする
- Gizmo & DataVisualization
  - データ可視化のフレームワークを作るのが目的。
  - 実際のゲームを動かしながらMachination的なシミュレーションができると良い
  - gephiを使うと良さそう
- GameSync https://www.slideshare.net/guerrillagames/creating-a-tools-pipeline-for-horizon-zero-dawn p.81
  - UnrealでもLightingなんかはリビルドが必要なのでどうやったら可能なのか

# dev

- Metaを生成
- AppとMetaの描画をラップする

```
UnityのGameObjectみたいなのをECS（Entity Component System）っていうらしい
https://www.gamedev.net/resources/_/technical/game-programming/understanding-component-entity-systems-r3013

libgdxにもある
https://github.com/libgdx/ashley

visuiというツールキットを調べていて知った
https://www.reddit.com/r/gamedev/comments/3edb3u/viseditor_general_purpose_editor_for_2d_games/
```


# UndoSystem

- Intent
- Transaction with Embedded DB https://github.com/tonsky/datascript