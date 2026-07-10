# Ian 小黑配图 · Claude Code Skill

为中文文章生成 Ian 小黑风格正文配图策略，输出可直接粘贴到 ChatGPT / DALL-E / Midjourney 的英文生图提示词。

## 安装

在终端执行以下命令（需要已安装 [Claude Code](https://claude.ai/code)）：

```bash
curl -fsSL https://raw.githubusercontent.com/guolili/ian-xiaohei-claude/main/ian-xiaohei.md \
  -o ~/.claude/commands/ian-xiaohei.md
```

安装后重启 Claude Code 即可。

## 使用方法

在 Claude Code 中输入：

```
/ian-xiaohei 【粘贴你的文章正文】
```

Claude 会输出：
1. **配图策略**（几张图、放哪里）
2. **逐张英文生图提示词**（直接粘贴到 ChatGPT/DALL-E 使用）
3. **QA 风险提示**（提醒常见生成问题和调整方法）

## 推荐生图工具

提示词效果最好：**ChatGPT（GPT-4o + DALL-E 3）**，对中文标注处理最稳定。

## 风格说明

- 视觉 IP：小黑（黑色实心小怪物，白点眼，认真做荒诞事）
- 风格：纯白背景 · 手绘线稿 · 大量留白 · 少量红橙蓝批注
- 尺寸：16:9 横版正文配图

原版 Codex Skill：[ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)

## 卸载

```bash
rm ~/.claude/commands/ian-xiaohei.md
```
