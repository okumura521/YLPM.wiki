main と一致させる手順（強制同期）
1)ターミナルで下記実行

git checkout {一致させたいbranch名}

git fetch origin main

git reset --hard origin/main

git push origin {一致させたいbranch名} --force

２）tempo側で[pull changes from remote]実行

<img width="519" height="244" alt="image" src="https://github.com/user-attachments/assets/8d273c00-e5e5-4017-ba7d-ea5b60e7f7ce" />
