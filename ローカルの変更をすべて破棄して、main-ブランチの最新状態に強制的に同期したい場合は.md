### 1. リモートの最新を取得
git fetch origin

### 2. ローカルをリモート main に強制的に合わせる
git reset --hard origin/main

### 3. 不要なファイルをクリーンアップ（未追跡ファイルも消す場合）
git clean -fd