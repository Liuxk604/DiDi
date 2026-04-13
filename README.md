# Ralph + Codex 快速上手

这份文档只讲一件事：如果你想用 `ralphy + codex` 开发一个 Web 项目，最短路径怎么走。

## 它们分别做什么

- `Codex`：负责完成一个具体开发任务，比如“做登录页”“修一个表单 bug”。
- `Ralphy`：负责读取任务清单，然后反复调用 `Codex` 去做下一项任务。
- 你：负责确认需求、验收结果、调整任务顺序。

一句话理解：

`Codex` 是干活的，`Ralphy` 是排活的。

## 先决条件

你本机至少要有：

- `Node.js 18+`
- `codex` 命令可用
- `git`

快速检查：

```powershell
node -v
codex --version
git --version
```

## 安装

全局安装 `Ralphy`：

```powershell
npm install -g ralphy-cli
```

检查是否安装成功：

```powershell
ralphy --version
ralphy --help
```

## 5 分钟上手

假设你现在要开发一个 Web 项目。

### 1. 先进入真实项目目录

例如：

```powershell
cd C:\Users\OS\Desktop\my-web-app
```

如果项目还没创建，可以先用你熟悉的脚手架建一个，例如 Next.js：

```powershell
npx create-next-app@latest my-web-app --ts --tailwind --eslint --app
cd my-web-app
git init
```

### 2. 初始化 Ralphy

```powershell
ralphy --init
```

这会生成：

- `.ralphy/config.yaml`
- `.ralphy/progress.txt`

### 3. 配好项目命令

打开 `.ralphy/config.yaml`，重点确认这几项是对的：

```yaml
commands:
  test: "npm test"
  lint: "npm run lint"
  build: "npm run build"
```

如果你的项目命令不是这几个，就改成真实命令。

### 4. 写任务清单

在项目根目录写一个 `PRD.md`。不要写得太虚，最好拆成一项一项的任务。

示例：

```md
# Website MVP

- [ ] Initialize app layout and shared styles
- [ ] Build homepage with hero, features, and CTA
- [ ] Build pricing page
- [ ] Build contact form with validation
- [ ] Add responsive navbar and footer
- [ ] Add tests and fix lint/build issues
```

### 5. 先用 dry-run 检查

先确认 `Ralphy` 能正确识别任务：

```powershell
ralphy --codex --dry-run --prd PRD.md --max-iterations 1
```

如果输出里能看到 `Tasks remaining` 和 `Task 1`，说明任务格式没问题。

### 6. 正式执行第一轮

建议一开始一次只跑一个任务：

```powershell
ralphy --codex --prd PRD.md --max-iterations 1 --no-commit
```

这样更稳，因为你可以每做完一项就检查一次结果。

### 7. 检查结果，再继续下一轮

每轮结束后，你做三件事：

- 看页面或功能是否符合预期
- 看 `git diff`
- 跑一次测试、lint 或 build

确认没问题后，再继续：

```powershell
ralphy --codex --prd PRD.md --max-iterations 1 --no-commit
```

## 从模糊 PRD 到 Web 项目的推荐流程

如果你手上的 PRD 很模糊，不建议直接丢给 `Ralphy`。

推荐这样做：

### 第一步：先让 Codex 帮你拆任务

先在项目目录里直接用 `codex`，让它只做“整理需求”，不要写代码。

你可以这样说：

```text
阅读我的 PRD.md，不要写代码。
把它拆成一个可执行的 MVP 任务清单：
1. 每个任务尽量小
2. 先基础设施，再页面，再交互，再测试
3. 输出为 Markdown checklist
```

然后把结果保存回 `PRD.md`。

### 第二步：再让 Ralphy 驱动 Codex 执行

```powershell
ralphy --codex --prd PRD.md --max-iterations 1 --no-commit
```

这样成功率会高很多。

## 常用命令

单个任务：

```powershell
ralphy --codex "add login page"
```

按 `PRD.md` 执行：

```powershell
ralphy --codex --prd PRD.md
```

只跑一轮：

```powershell
ralphy --codex --prd PRD.md --max-iterations 1
```

不自动提交：

```powershell
ralphy --codex --prd PRD.md --no-commit
```

跳过测试和 lint：

```powershell
ralphy --codex --prd PRD.md --fast
```

并行执行独立任务：

```powershell
ralphy --codex --prd PRD.md --parallel --sandbox --max-parallel 3
```

查看当前配置：

```powershell
ralphy --config
```

增加一条全局规则：

```powershell
ralphy --add-rule "Keep changes minimal and do not touch lock files"
```

## 什么时候适合并行

适合并行：

- 首页、定价页、联系页这种彼此独立的页面
- 文档、样式、展示组件这类耦合较低的任务

不适合并行：

- 项目刚初始化
- 正在搭认证、数据库、状态管理
- 正在建立全局组件体系

经验做法：前期串行，后期再并行。

## 常见坑

- PRD 太模糊：`Ralphy` 会执行任务，不会替你做大量产品决策。
- 任务太大：一个任务跨太多页面和模块，`Codex` 容易失控。
- 配置命令不准：`.ralphy/config.yaml` 里的 `test/lint/build` 一定要改成真实命令。
- 一开始就全自动跑到底：建议先 `--max-iterations 1 --no-commit`。
- 一开始就并行：前期基础设施阶段通常不适合。

## 最短推荐用法

如果你只想记住一套最稳的流程，就记下面这 5 步：

1. 进入你的项目目录
2. 运行 `ralphy --init`
3. 写一个清晰的 `PRD.md`
4. 先运行 `ralphy --codex --dry-run --prd PRD.md --max-iterations 1`
5. 再运行 `ralphy --codex --prd PRD.md --max-iterations 1 --no-commit`

这就是 `ralphy + codex` 最实用的入门方式。
