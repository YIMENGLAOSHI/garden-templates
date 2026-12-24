# garden-templates · 领域模板包


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-templates/commits/main) · **门户与治理**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

> 回答：一个新项目开工时，能否一键拿到本领域的全套合规模板？

本仓提供四个领域的可 fork 全套模板，每个自包含、无外部依赖：

| 领域 | 关键失效模式 | 适用 |
|---|---|---|
| 材料科学 | 热触发不等于电触发、基底应变混杂 | 薄膜/相变/掺杂 |
| 电子器件 | 形成窗口、状态漂移、读干扰、串扰 | 忆阻器/晶体管/传感器 |
| AI 与计算 | 基线未调优、留出集用训练集、跨材料过拟合 | 代理模型/仿真对齐/XAI |
| 审计与治理 | 假绿、.pyc 混入、嵌套转义、台账旁路 | 元审计/CI 门禁 |

每套含：预注册模板 + 阶段门评审表 + 失效模式清单 + 对照设计指南 + 数据纪律。
详情见 docs/领域模板说明.md。

---

**跨线连接层**：[映射表](https://github.com/YIMENGLAOSHI/garden-crosswalk) · [领域模板](https://github.com/YIMENGLAOSHI/garden-templates) · [端到端演示](https://github.com/YIMENGLAOSHI/garden-demo) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)

---

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 领域专用模板包：材料/器件/AI/审计四大领域各一套可 fork 的全套模板 |
| 所属体系 | 门户与治理 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 10 次提交 / 2026-12-12 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

**花园运营层**：[状态登记](https://github.com/YIMENGLAOSHI/garden-registry) · [证据链（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [自我审计（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 四类领域模板说明、Zenodo 发布 runbook |

## 复现命令

```bash
# 模板覆盖率自检（与 CI 一致）
python3 - <<'PY'
text = open("docs/领域模板说明.md", encoding="utf-8").read()
for n in (1, 2, 3, 4):
    assert ("## 领域 %d" % n) in text, "missing 领域 %d" % n
print("template coverage OK (4 domains)")
PY
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-device-briefs](https://github.com/YIMENGLAOSHI/garden-device-briefs) | 专利模板的真实应用例（P1–P6） |
