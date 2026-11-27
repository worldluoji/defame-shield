# 参与贡献

感谢你愿意改进 dsh!本项目以 MIT 协议开源,欢迎提交 issue、文档修正和代码 PR。

在动手之前,请先阅读 [法律免责声明](docs/法律免责声明.md):这是法律工具,任何改动都要优先保证输出内容的安全与克制。

## 提交 issue

- **Bug**:说明复现步骤、命令与参数(请脱敏当事人信息)、期望行为、实际行为、Node/pnpm 版本。
- **需求**:说明使用场景和想解决的问题,而不只是期望的实现方式。
- **法律内容纠错**:请附上法条出处与现行有效版本;涉及 JS 反点策略或内置法条登记(`src/data/statutes.ts`)的修正尤受欢迎。
- 不要贴真实案件材料、身份证号、联系方式或完整起诉状。

## 开发环境

要求 Node ≥ 18.17 和 pnpm。

```bash
git clone https://github.com/worldluoji/defame-shield.git
cd defame-shield
./scripts/setup.sh          # 一键安装依赖;有 uv 时可选装 MarkItDown 增强
pnpm dev -- --help          # 无需 build 直接跑 CLI
```

不需要全局安装 `dsh` 即可开发和测试。

## 常用命令

```bash
pnpm dev -- <args>                       # 开发模式运行 CLI (tsx)
pnpm test                                # 全量单元测试 (不联网)
pnpm test __tests__/simulator.test.ts    # 单个测试文件
pnpm test -t "用例名关键字"               # 单个用例
pnpm typecheck                           # tsc --noEmit
pnpm lint                                # eslint
pnpm build                               # tsc → dist/ + 拷贝模板
```

smoke 测试可用样本 `data/cases/def-sample-001/`。

## 代码约定

- ESM:源码互相 import 带 `.js` 扩展名;`@/*` 别名指向 `src/*`。
- TypeScript `strict` + `noUncheckedIndexedAccess`:数组/Map 索引结果可能是 `undefined`,必须处理。
- 用户可见输出、代码注释、commit message 使用中文;commit 风格 `feat(defame-shield): ...`。
- 案件数据是纯 JSON/Markdown 文件,不引入数据库或外部服务。
- 生成物 `data/cases/*/outputs/*.md` 已 gitignore,不要提交真实案件数据。

## 领域不变量 (务必保持)

法律场景的产品规则优先于代码便利:

1. **绝不编造案号** — 类案参考只用"裁判要点式"(`title`/`holding`/`applicableWhen`)。
2. **不虚构事实** — 案件特有事实一律留 `[待补充: ...]` 占位符由律师填写;self-check 会把残留占位符判为 CRITICAL 漏洞。
3. **双模式强制** — 任何 LLM 功能必须保留 `--draft`/rule 纯模板路径,无网络、无 API key 也能用;测试只走 draft/rule 模式。
4. **输出必附免责声明** — 所有生成文书末尾保留"不构成律师法律意见"提示。

修改模板 (`src/templates/`)、反点策略 (`src/rebuttal/`) 或生成器 (`src/generators/`) 时请特别核对以上四条,并补上相应测试。

## 提交 PR

1. 从 `main` 开分支,一个 PR 只做一件事。
2. 提交前跑通 `pnpm test && pnpm typecheck && pnpm lint && pnpm build`。
3. PR 描述写明:问题背景、改动内容、验证方式;涉及输出文案时贴前后对比。
4. 首次贡献者请先提 issue 沟通方向,避免大改被拒。

提交即表示你同意:你的贡献按本项目的 [MIT License](LICENSE) 开源,且你有权提交该贡献。
