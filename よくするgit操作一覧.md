### ローカルの変更は破棄して、メインからpullして新しいブランチを作る手順

 1. リモートの最新を取得
git fetch origin

 2. ローカルをリモート main に強制的に合わせる（変更はすべて破棄される）
git reset --hard origin/main

 3. 念のため未追跡ファイルも削除したい場合
git clean -fd

 4. 新しいブランチを作成して切り替え
git checkout -b feature/new-branch
### Git でブランチを「メイン（main）」に向ける
git checkout main

### コミット取消

✅ 状況別の対処法
🟡 1. まだ push していない場合（ローカルだけ）
🔁 方法A：git reset --soft HEAD~1（コミットだけ取り消す）
git reset --soft HEAD~1


- 最新の1コミットを取り消して、変更内容はステージ状態のまま残る。
- すぐ別ブランチに移したいときに便利。
🔁 方法B：git reset --mixed HEAD~1（コミット＋ステージ解除）
git reset HEAD~1


- コミットを取り消し、変更内容は 作業ディレクトリに残る（未ステージ状態）。
🔁 方法C：git reset --hard HEAD~1（完全に消す）
git reset --hard HEAD~1


- コミットも変更も完全に削除。⚠️ 元に戻せません。

🔴 2. すでに push してしまった場合
🛑 方法D：git revert（履歴を残して取り消す）
git revert <コミットID>


- 取り消し専用の「逆コミット」を作成。
- チーム開発やCI連携がある場合は この方法が安全。

🛠️ 方法1：git cherry-pick（特定のコミットだけを取り込む）例
- Cの変更コミットを確認
git log C
- → 取り込みたいコミットのハッシュ（例：abc123）を確認
- main（D）にチェックアウト
git checkout main
- Cのコミットを cherry-pick
git cherry-pick abc123
👉 これで、Cの変更だけが D に追加される
複数コミットある場合は、cherry-pick を複数回行うか、範囲指定も可能。

サーバー側

git pull origin main