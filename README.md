#  手写 react 框架开篇

## 12.3
- Multi-repo 和 MOno-repo 区别 ？   **分而治之** 与 **合而规范之**

- 使用 pnpm 管理工具
  -  全局安装 + 初始化(pnpm init)
  - pnpm-wrkspace.yaml

- 定义开发规范
  - 代码规范与修复
  - pnpm i eslint -D -w
  - pnpm i prettier -D -w
  - pnpm i husky -D -w
  - 初始化
    -  npx eslint --init
  - 使用eslint 和 prettier 代码质量检查    代码格式检查
  - commit 规范检查   husky
