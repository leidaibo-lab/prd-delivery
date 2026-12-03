# 仓库协作约定

使用中文。此仓库维护可供其他项目复用的 [prd-delivery Skill](.agents/skills/prd-delivery/SKILL.md)。

- 修改前查看现有变更和相关规范。通用协作流程归入 `SKILL.md`，具体规则归入其 `references/` 下对应文档。目标项目专属的角色、权限与技术栈由使用方定义。
- 规则变更后，沿引用核对受影响的页面说明、验收用例和示例，确保整个 Skill 目录复制到其他项目后仍可独立使用。
- 交付时根据 Git 差异说明关键变更和验证结果。提交信息使用 `type(scope): message`。
