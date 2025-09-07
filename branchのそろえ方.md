main と一致させる手順（強制同期）

git checkout {一致させたいbranch名}

git fetch origin main

git reset --hard origin/main

git push origin {一致させたいbranch名} --force