### ローカルの変更をすべて破棄して、main ブランチの最新状態に強制的に同期したい場合は

 1. リモートの最新を取得
git fetch origin

 2. ローカルをリモート main に強制的に合わせる
git reset --hard origin/main

 3. 不要なファイルをクリーンアップ（未追跡ファイルも消す場合）
git clean -fd


### ローカルの変更は破棄して、メインからpullして新しいブランチを作る手順

 1. リモートの最新を取得
git fetch origin

 2. ローカルをリモート main に強制的に合わせる（変更はすべて破棄される）
git reset --hard origin/main

 3. 念のため未追跡ファイルも削除したい場合
git clean -fd

 4. 新しいブランチを作成して切り替え
git checkout -b feature/new-branch