# UAT screenshots — v1.2.1

Captured automatically by `scripts/screenshots.js` against the running stack (`http://127.0.0.1:42210/api`, `http://127.0.0.1:42211`)
using headless Chromium at `chrome.exe`. Session: owner@zsaas.test (zh-CN).

Every panel screenshot shows one screen section together with all of its tabs, forms, tables and buttons,
so the control coverage matches `docs/pmp/BUTTON_INVENTORY.md`.

| File | Section | What it evidences |
|---|---|---|
| `00-auth/01-login.png` | Authentication | Email/password sign-in and first-run bootstrap entry |
| `01-command-center/00-full-page.png` | 作战总览 | Whole screen (all panels stacked, full page) |
| `01-command-center/01-core-metrics.png` | 核心指标 / Core metrics | Panel with its tabs, forms and buttons |
| `01-command-center/02-omnichannel-funnel.png` | 全域运营漏斗 / Omnichannel funnel | Panel with its tabs, forms and buttons |
| `01-command-center/03-quick-launch.png` | 快捷发起 / Quick launch | Panel with its tabs, forms and buttons |
| `01-command-center/04-provider-readiness.png` | 供应商接入状态 / Provider readiness | Panel with its tabs, forms and buttons |
| `01-command-center/05-ai-task-feed.png` | AI 任务动态 / AI task feed | Panel with its tabs, forms and buttons |
| `02-acquisition/00-full-page.png` | 获客与 GEO | Whole screen (all panels stacked, full page) |
| `02-acquisition/01-public-channel-onboarding.png` | 公域渠道接入 / Public channel onboarding | Panel with its tabs, forms and buttons |
| `02-acquisition/02-lead-pool.png` | 线索池 / Lead pool | Panel with its tabs, forms and buttons |
| `02-acquisition/03-referral-advocates.png` | 加我推荐官 / Referral advocates | Panel with its tabs, forms and buttons |
| `02-acquisition/04-geo-brand-visibility.png` | GEO 品牌可见度 / GEO brand visibility | Panel with its tabs, forms and buttons |
| `03-conversion/00-full-page.png` | 转化中心 | Whole screen (all panels stacked, full page) |
| `03-conversion/01-promotions-and-first-order-conversion.png` | 促销与首单转化 / Promotions and first-order conversion | Panel with its tabs, forms and buttons |
| `03-conversion/02-coupons.png` | 优惠券 / Coupons | Panel with its tabs, forms and buttons |
| `03-conversion/03-tags-segments-and-campaigns.png` | 标签、人群与营销活动 / Tags, segments and campaigns | Panel with its tabs, forms and buttons |
| `03-conversion/04-subscriptions.png` | 周期购订阅 / Subscriptions (周期购) | Panel with its tabs, forms and buttons |
| `03-conversion/05-dormant-revival.png` | 沉睡唤醒 / Dormant revival (沉睡唤醒) | Panel with its tabs, forms and buttons |
| `03-conversion/06-quote-lab.png` | 报价试算台 / Quote lab | Panel with its tabs, forms and buttons |
| `03-conversion/07-order-desk.png` | 订单工作台 / Order desk | Panel with its tabs, forms and buttons |
| `03-conversion/08-members-and-points.png` | 会员与积分 / Members and points | Panel with its tabs, forms and buttons |
| `04-foundation/00-full-page.png` | SaaS 数字底座 | Whole screen (all panels stacked, full page) |
| `04-foundation/01-catalog-and-stock-ledger.png` | 商品与库存台账 / Catalog and stock ledger | Panel with its tabs, forms and buttons |
| `04-foundation/02-order-reward-rules.png` | 订单有礼规则 / Order reward rules | Panel with its tabs, forms and buttons |
| `04-foundation/03-sop-ma-automation.png` | SOP / MA 自动化 / SOP / MA automation | Panel with its tabs, forms and buttons |
| `04-foundation/04-storefront-decoration.png` | 微商城装修 / Storefront decoration | Panel with its tabs, forms and buttons |
| `04-foundation/05-store-operations.png` | 店铺运营 / Store operations | Panel with its tabs, forms and buttons |
| `04-foundation/06-script-library.png` | 话术库 / Script library (话术库) | Panel with its tabs, forms and buttons |
| `04-foundation/07-webhooks.png` | Webhook 推送 / Webhooks | Panel with its tabs, forms and buttons |
| `04-foundation/08-open-api-and-reuse-keys.png` | 开放 API 与复用密钥 / Open API and reuse keys | Panel with its tabs, forms and buttons |
| `05-ai-brain/00-full-page.png` | AI 大脑工作室 | Whole screen (all panels stacked, full page) |
| `05-ai-brain/01-zsaas-agent-runtime-url.png` | 未配置（环境变量 ZSAAS_AGENT_RUNTIME_URL） | Panel with its tabs, forms and buttons |
| `05-ai-brain/02-agent-roster.png` | 智能体阵容 / Agent roster | Panel with its tabs, forms and buttons |
| `05-ai-brain/03-submit-a-task.png` | 发起任务 / Submit a task | Panel with its tabs, forms and buttons |
| `05-ai-brain/04-task-records.png` | 任务记录 / Task records | Panel with its tabs, forms and buttons |
| `06-analytics-governance/00-full-page.png` | 分析与治理 | Whole screen (all panels stacked, full page) |
| `06-analytics-governance/01-gmv-trend.png` | 成交趋势 / GMV trend | Panel with its tabs, forms and buttons |
| `06-analytics-governance/02-reports-and-rfm-profile.png` | 报告与 RFM 画像 / Reports and RFM profile | Panel with its tabs, forms and buttons |
| `06-analytics-governance/03-content-studio.png` | 内容工作室 / Content studio | Panel with its tabs, forms and buttons |
| `06-analytics-governance/04-audit-log.png` | 审计日志 / Audit log | Panel with its tabs, forms and buttons |
| `06-analytics-governance/05-system-health.png` | 系统健康 / System health | Panel with its tabs, forms and buttons |
| `06-analytics-governance/06-tenant-settings.png` | 租户设置 / Tenant settings | Panel with its tabs, forms and buttons |
| `07-shell/01-command-palette.png` | Command palette | Global page search overlay opened from the top bar |
| `07-shell/02-sidebar-collapsed.png` | Collapsed navigation | Sidebar icon rail state with the page canvas widened |
| `07-shell/03-locale-en-command-center.png` | English locale | Full bilingual parity: same screen rendered in en-US |
| `08-responsive/mobile-320-01-command-center.png` | 01-command-center @320 | Mobile layout, bottom tabs, no horizontal overflow |
| `08-responsive/mobile-320-02-acquisition.png` | 02-acquisition @320 | Mobile layout, bottom tabs, no horizontal overflow |
| `08-responsive/mobile-320-03-conversion.png` | 03-conversion @320 | Mobile layout, bottom tabs, no horizontal overflow |
| `08-responsive/mobile-320-04-foundation.png` | 04-foundation @320 | Mobile layout, bottom tabs, no horizontal overflow |
| `08-responsive/mobile-320-05-ai-brain.png` | 05-ai-brain @320 | Mobile layout, bottom tabs, no horizontal overflow |
| `08-responsive/mobile-320-06-analytics-governance.png` | 06-analytics-governance @320 | Mobile layout, bottom tabs, no horizontal overflow |
| `08-responsive/mobile-320-search-overlay.png` | Mobile search overlay | Full-screen page jump dialog on a 320px viewport |
| `08-responsive/tablet-768-01-command-center.png` | 01-command-center @768 | Tablet two-column panel flow |
| `08-responsive/tablet-768-02-acquisition.png` | 02-acquisition @768 | Tablet two-column panel flow |
| `08-responsive/tablet-768-03-conversion.png` | 03-conversion @768 | Tablet two-column panel flow |
| `08-responsive/tablet-768-04-foundation.png` | 04-foundation @768 | Tablet two-column panel flow |
| `08-responsive/tablet-768-05-ai-brain.png` | 05-ai-brain @768 | Tablet two-column panel flow |
| `08-responsive/tablet-768-06-analytics-governance.png` | 06-analytics-governance @768 | Tablet two-column panel flow |

Regenerate with: `node scripts/screenshots.js --version 1.2.1` while the API and web servers are running.
