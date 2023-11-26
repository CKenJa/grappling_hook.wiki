# score_holder
objectiveはckenja.ghook
- #[数字]: 定数
- #nofall_timer: 落下ダメージの無効化に使うAECの定期召喚のタイマー
- #id: プレイヤーID割り当て用
itiji
- #temp.id: idの一時保存。プレイヤーの処理の最初に。
- #temp.using.exit クリック二回目か検知に使うやつ

# objective
- ckenja.ghook
  - プレイヤーならプレイヤーID
  - 
- ckenja.ghook.x
- ckenja.ghook.y
- ckenja.ghook.z
- ckenja.ghook.l

# tag
- ckenja.ghook.player.using_item.before 使い終わり検知用。tickの最初にこれがついてて、かつクリックしてなかったら長押し終わり検知
- ckenja.ghook.player.using_item.first_exited クリックが(初期状態から数えて)2回目ならついてるタグ。
- ckenja.ghook.hook フック用のコウモリについてるタグ