# GameBaseGit運用
- repositoryは一元管理したい
- ゲーム開発自体はgame/◯◯でブランチを切る
  - もし開発する際に更にブランチを切りたい場合はgame/◯◯/develop のようにブランチを切る
- mainに直接コミットは禁止とする 都度devからMRを介してMerge

### 想定Gitフロー

```mermaid 
gitGraph
    commit id:"基盤" tag: "v1.0"
    commit id:"v1.0.0"
    branch game/game_1
    commit id:"基盤を利用したゲーム作成"
    commit id:"開発"
    commit id:"完成"
    branch dev
    checkout dev
    commit id: "game/game_1 特有の機能を消す"
    commit id: "リファクタリング"
    checkout main
    merge dev id:"mainへのMergeはdevからしかしない"
    commit id:"versionCode更新 v2.0" tag: "v2.0"
    branch game/game_2
    commit id:"ゲーム作成"
    commit id:"開発_2"
    checkout game/game_1
    commit id:"運用における更新作業"
    merge main id:"基盤v2.0を使いたくなったのでMerge"
    commit id:"運用開発"
    checkout dev
    merge game/game_2 id:"game_2で基盤の更新があるのでMerge"
    merge game/game_1 id:"game_1で基盤の更新があるのでMerge"
    commit id: "特有の機能を消す"
    checkout main
    merge dev
    commit id:"versionCode更新 v3.0" tag: "v3.0"
```