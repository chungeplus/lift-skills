# lift-skills

`lift-skills` 是一个通用的 skills 仓库，当前主要收录可复用的通用型 skills。

用户可以直接下载这个仓库，把需要的 skill 文件夹复制到自己的 `skills` 目录中使用。

## 使用方式

1. 下载或克隆本仓库
2. 选择需要的 skill 文件夹
3. 复制到自己的 `skills` 目录
4. 在支持自定义 skills 的工具或工作流中调用对应 skill

## Quick Start

目录示例：

```text
your-skills/
└── refine-and-self-review-generic/
    └── SKILL.md
```

调用示例：

`使用 refine-and-self-review-generic 继续完善当前方案`

## 当前 Skills

### `refine-and-self-review-generic`

作用：

- 处理代码、文档、设计、方案、分析说明等已有内容的“优化、补充、润色、修复、继续完善、重构、重做、换风格、合并、迁移”这类请求

功能：

- 先完成当前任务
- 再基于最新结果做一轮真实、克制的自审
- 在固定输出格式场景下保留内部快速检查，但不破坏目标格式
- 如果用户接受上一轮自审建议，会继续执行该建议并基于最新结果再次自审
- 如果验证受限于环境、权限、登录、工具可用性或确认边界，会明确说明阻塞原因、未覆盖范围和残余风险

适用场景：

- 已有代码或脚本的修改、补齐、重构
- 已有文档、方案、说明稿的完善与润色
- 已有页面、设计稿、交付物的继续优化
- 对当前结果继续做一轮质量复查和下一步建议梳理

## 目录结构

```text
lift-skills/
├── CHANGELOG.md
├── README.md
├── LICENSE
└── refine-and-self-review-generic/
    └── SKILL.md
```

## License

MIT License，详见 [LICENSE](./LICENSE)。

## 更新记录

详见 [CHANGELOG.md](./CHANGELOG.md)。
当前 changelog 按“仓库级”和“skill 级”分别记录，便于后续继续收录新的 skills。
