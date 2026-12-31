<h1 align="center">MeritLens</h1>

<p align="center">
  <strong>鉴物 · 让每一次购买决定都有依据</strong><br>
  面向 AI Agent 的产品研究与购买决策 Skill
</p>

<p align="center">简体中文 · <a href="README.en.md">English</a></p>

---

看中一件商品，却不知道同价位有没有更好的选择？MeritLens 从真实需求出发，核对具体型号、实测、负面反馈和生命周期，再给出有依据的推荐。默认面向中国大陆市场。

## 核心能力

| 场景 | MeritLens 能做什么 |
| --- | --- |
| 单品研究 | 核对规格、独立测试、长期缺点及售后风险 |
| 品牌内选型 | 比较不同代际、版本及溢价是否值得 |
| 同价位竞品 | 主动发现其他品牌替代品，减少信息差 |
| 需求导向 | 先筛选硬性预算与兼容性，再权衡偏好 |
| 产品避雷 | 优先最新、追加和负面反馈，区分个案与普遍风险 |
| 升级决策 | 考虑支持周期、维护成本和等待新品的价值 |

同时提供[品类专项研究指南](references/categories/general.md)、[个人购买画像规则](references/profile.md)、[生命周期评估](references/evaluation.md)和[跨 Skill 交接协议](references/integrations.md)。

## 快速开始

将本仓库放入支持 Agent Skills 的宿主可读取位置，或直接要求 Agent 读取 [SKILL.md](SKILL.md)。无需独立服务器、浏览器爬虫或数据库服务。

```text
请按 MeritLens 的 SKILL.md 研究：
我通勤坐公交，不喜欢封闭式耳塞，预算含运费 1400 元。
AirPods 4 两个版本怎么选？还有哪些其他品牌值得考虑？
```

Agent 应先核对硬预算、型号和同用途候选；从品牌官方、独立评测、公开社区、投诉与监管资料交叉验证。不能核实的价格或安全信息明确标注，必要时建议暂缓购买。

[查看真实公开资料研究示例 →](tests/public/airpods.md)

## 数据与联动

- 画像默认不写入；经用户明确确认后，可使用仓库外私有 JSON 文件保存长期偏好。该格式本身不提供加密或自动同步。
- 可按授权接收 Finora 的必要预算摘要或 GiftMuse 的礼物需求，不读取完整账本或关系档案；不存在自动数据连接。
- 依赖宿主的联网能力，只研究公开或明确获授权的资料。没有实时价格聚合、自动下单和访问限制绕过。

## 验证

```bash
python -B -X utf8 -m unittest discover -s tests -v
```

静态契约测试检查入口、核心规则和样例隔离；另有[合成场景](tests/synthetic/cases.md)及真实公开研究示例。静态测试通过不代表实际联网渠道、模型行为或真实画像持久化已经验收。
