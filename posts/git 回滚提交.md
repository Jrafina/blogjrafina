#  git 回滚提交

## 回滚示例

1. 查看历史提交`Git 提交哈希`

   ```bash
   git log --oneline --graph --all
   
   # 示例输出
   * 290d840 (HEAD -> main, origin/main) 回退到 4c5fc9f 的状态
   * 0e53c8d 改动versions.json,macos: 1.0
   * bdbaa34 改动tsconfig.json,target: ES2021
   * 4c5fc9f 把package.json的version改了
   * 949a0e9 初始提交
   
   # 其中“290d840”、“0e53c8d” ......就是Git 提交哈希
   ```

2. 回滚并提交一个新的commit

   ```bash
   git revert --no-commit 4c5fc9f..HEAD
   
   git commit -m "回退到 4c5fc9f 的状态"
   
   git push
   ```

## 查找

1. 通过`git 提交哈希值`查找`提交备注`

   ```bash
   git log --all --oneline | grep -i '^bdbaa34'
   
   # 示例输出
   bdbaa34 改动tsconfig.json,target: ES2021
   ```

2. 通过`提交备注`查找`git 提交哈希值`

   ```bash
   git log --all --oneline --grep=ES
   
   # 示例输出
   bdbaa34 改动tsconfig.json,target: ES2021
   ```

   