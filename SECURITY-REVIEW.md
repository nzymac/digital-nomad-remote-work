# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`digital-nomad-remote-work` ← [greatghoul/remote-working](https://github.com/greatghoul/remote-working) @ `460a590df0fab2eb1e2c0afd75f66510b0124f1f`
**审查日期**：2026-12-01
**审查结论**：🟢 低风险 / 🟡 外链时效性

## 审查范围

13 个 Markdown + 1 个 LICENSE，无代码、无依赖、无脚本。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- 纯文档仓库，不含任何可执行代码，供应链风险为零。
- 扫描命中 111 处明文 http:// 外链（多为 2018–2021 年的中文博客、论坛链接），以及 8 个非常规 TLD 域名（`*.xyz` / `*.work` / `*.top`）链接 —— 均为**阅读用外链**，不构成代码执行风险，但存在跳转风险（短链/过期页/广告跳转）。
- 上游 MIT 许可，允许再分发与修改。

## 移植时已执行的动作

- MIT LICENSE 原样保留。
- 未改动任何正文内容。

## 使用建议与残留风险

- 打开外链前确认域名，警惕跳转页与仿冒下载站。
- 签证、税务等政策类内容已过时，请以目的地官方口径为准。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
