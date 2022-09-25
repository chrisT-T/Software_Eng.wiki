# 项目开发规范

## Commit

### Commit Message

我们使用 CommitLint 来规范 Commit 附加信息的写法，大体规则如下

```bash
    git commit -m <type>[optional scope]: <description>
```

- type: 修改类型
- scope: 修改范围
- description：修改描述

|type| Description|
|---| ---|
init    |初始化
feat    |新特性、新功能
fix	    |修改bug
refactor|代码重构
optimize|优化相关
docs    |文档修改
chore   |其他修改 
style	|代码格式修改
ci 	    |持续集成修改

下面这些还未被加入进规则中

|type| Description|
|---|---|
build   |编译相关的修改
revert	|回滚到上一个版本
test	|测试用例修改

### Other

- 提交粒度不应过大，建议不超过 300 行代码
- 不要 Commit 除源代码外的其他东西
    - 例如 node_modules，数据库文件等
    - 写好 .gitignore

## Github Flow

我们使用 Github Flow 来作为我们的工作流，简单来说就是我们的仓库中只有一个长期存在的主分支，进行修改时从仓库中新拉出来一个分支进行修改，修改结束后提交 Pull Request，Review 之后 Merge 进主分支。

## Branch

对于分支的名称，我们进行如下约定

```
(type)/(description)
```

其中 type 使用和 CommitLint 一致的约定

## Issue

我们使用 Github Issue 进行任务管理，被分配 Issue 的人需要在完成任务后 Close 掉对应的 Issue

### Issue Format

#### Bug

- 使用尽量小的描述，避免 “后端挂了” 这样的描述

大概格式如下

- Bug 描述
- 复现方法
- 问题截图（可选）
- 其他说明（可选）

## Github Project

我们用这个东西进行任务分配和进度追踪

## Pull Request

当一个分支结束后，分支上的开发者需要提交 Pull Request，并在提交 PR 时对自己的 Reviewer 提出 Review Request。

Reviewer 可能会拒绝 PR 提交的代码（Change Requested），此时分支的编写者继续在此分支上进行修改，完成修改后提出 Re-Reveiw，直至获得 Approve 后 Merge 进主分支

## Code Review

Reviewer 需要做如下的事情

- 检查代码是否有明显的 Bug
- 检查代码是否遵循了良好的编程规范
- 检查代码是否有明显的可优化项并给出建设性的反馈意见

我们约定

- 每个 Pull Request 只有在获得至少一个 Reviewer 的 Approval 之后才能 merge 进主分支

## CI/CD

我们准备使用 Github Action 和 Docker 来实现 CI/CD。

## Coding Style

我们的前端遵循 ESLint 给出的规范即可，后端再说。

## DataBase

- SQL 关键字全部大写，如 SELECT WHERE
- 不要 `SELECT *`
- 不要使用字符串拼接写含有变量的 SQL 语句

## Test

我们多少要整一些单元测试并集成进 CI 里