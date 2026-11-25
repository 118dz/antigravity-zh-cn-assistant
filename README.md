# 简体中文全局助手 (zh-cn-assistant)

为 **Google Antigravity**（桌面端 Antigravity 2.0 与 Antigravity IDE 通用）提供全局简体中文交互规则插件。

## 功能说明

启用本插件后，AI 智能体会在所有对话和工作区中自动加载中文规则：

- 默认使用**简体中文**进行日常对话回复、需求澄清、任务状态汇报（Steps / Focus）与技术解答；
- 默认使用**简体中文**编写实施计划、研究总结与 Artifact 文档；
- 保留代码标识符、命令行参数、文件路径、API 名称及原始报错日志的英文原貌，避免歧义；
- 新建项目代码注释默认优先使用简体中文（已有明确语言风格的代码库遵循原项目惯例）。

## 安装方法

将本仓库克隆至本地 Antigravity 全局插件目录即可自动加载生效（无需重启）：

```bash
git clone https://github.com/118dz/antigravity-zh-cn-assistant.git ~/.gemini/config/plugins/zh-cn-assistant
```

## 管理开关

可在 Antigravity 左侧边栏 **Customizations（自定义 / 插件管理）** 中找到 **简体中文全局助手**，随时一键开启或关闭。
