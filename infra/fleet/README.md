# `infra/fleet/` · 自用机队（`vpn-*`）的工具链

> 日期：2026-09-05 · 性质：**执行手册**（脚本的使用说明）
> 状态：**已实现并在真机上跑过**（2026-09-05）—— 见 §2 的实现台账，每一行都写了「跑没跑过、在哪跑的」。
> 事实源：[docs/04-ops/personal-fleet-runbook.md](../../docs/04-ops/personal-fleet-runbook.md)
> 关联：[ADR 0017](../../docs/05-adr/0017-personal-fleet-in-repo.md)（本目录存在的裁决，用户 2026-09-05 按修订批准）、
> [as-built-personal-fleet.md](../../docs/02-architecture/as-built-personal-fleet.md)（现状）、
> [`infra/node/`](../node/)（商用队的同类目录；本目录**复用它的守卫逻辑，不复用它的前缀**）

---

## 1 · 🔴 这个目录和 `infra/node/` 是两支机队，不要混

| | `infra/node/`（商用队） | `infra/fleet/`（自用队，本目录） |
|---|---|---|
| 资源前缀 | `bp-*` | `vpn-*` |
| 网络标签 | `bp-node` | `vpn-node` |
| 服务账号 | `bp-node-sa`（零角色） | `vpn-node-sa`（只有 `logging.logWriter` + `monitoring.metricWriter`） |
| 网络层级 | **硬编码 `STANDARD`**（ADR 0008 明令不给开关） | **必须显式 `--network-tier`**（要跑 A/B） |
| 配置下发 | v2node ← 面板 | 本地生成器 → Cloudflare Worker + KV |
| 服务对象 | babel.plus 付费用户 | 用户本人 |

[ADR 0017](../../docs/05-adr/0017-personal-fleet-in-repo.md) 的裁决是**「同仓不同队」：共享设计与工具，不共享任何一份 GCP 资源、订阅通路或计费。**
隔离由 `infra/scripts/verify-isolation.sh` 守（期望读 [`fleet.json`](fleet.json)），唯一一条 GCP 强制的隔离是 `vpn-deny-from-bp`。

---

## 2 · 实现台账（**看这一栏再动手**）

| 文件 | 干什么 | 状态（2026-09-05） |
|---|---|---|
| `fleet.json` | 机队清单：非机密拓扑 + 隔离期望 + 订阅/日报参数。**入库**（D7），是 `verify-isolation.sh` / `gen-subscription.py` / Worker `/fleet` 的唯一事实源 | ✅ 3 台（`vpn-jp` / `vpn-us` / `vpn-sg`）全部 `running` |
| `worker/` | Cloudflare Worker `fleet-sub`：订阅下发 `GET /p/<token>/<file>`、巡检 `POST /ingest/<token>`、`GET /fleet`、cron 日报（应用「胖猫」优先，webhook 备选）、`/admin/*` | ✅ 已部署，自定义域 **`https://sub.telloria.com`**（D5，2026-09-05；workers.dev 地址保留为发布验证）；订阅头实测正确；cron `37 0 * * *`；首条真实日报 15:53 CST 发送成功 |
| `gen-subscription.py` | 从 `fleet.json` + `.secrets.env` 渲染四种产物（+ 自托管 CN CIDR） | ✅ 渲染 10 条（公告伪节点 + 9 通路，含 `vpn-sg` 的 SG-HY2 / SG-Reality）；**真机客户端未加载** |
| `publish-subscription.sh` | 产物 / 设备 token / 节点 token / fleet 副本 → KV；`--revoke`、`--refresh-cn-cidr`、`--list` | ✅ 已发布；`curl` 实测 200 + `subscription-userinfo`；未知 token 404 |
| `healthcheck.sh` | 节点侧五组巡检 → `/var/lib/fleet/latest.json` → `POST /ingest` | ✅ 三台都跑过并上报成功，互探全通 |
| `healthcheck-install.sh` | 本机执行：IAP SSH + stdin 把上一项装成 systemd timer（每小时 :30 UTC，23:30 为 daily） | ✅ 三台已装 |
| `daily-report.py` | 本机侧：`--preview` / `--send`（从 Worker 取卡片或 `--source nodes` 本地渲染兜底；发送走应用「胖猫」，复用 `feishu-notify.sh --card`） | 🔶 `--preview` 走 Worker 路径已验；`--send` 的本机路径未跑（首条是经 Worker `/admin/report/send` 发的） |
| `create-vpn-node.sh` | 建自用队节点（`infra/node/create-node.sh` 的 `vpn-` 变体，显式层级） | ✅ 第一次真实执行建成 `vpn-sg`（[evidence](../../docs/evidence/fleet-node-provision-vpn-sg-20260905/)） |
| `setup-vpn-node.sh` | 装机：xray REALITY + Hysteria2（salamander、自签、bing 伪装）、sysctl、unattended-upgrades + 内核更新错峰自动重启（必填 `AUTO_REBOOT_TIME` = `fleet.json` 的 `auto_reboot_utc`）、SSH 加固；钉版 `XRAY_VER` v26.3.27 / `HY2_VER` v2.14.0 | ✅ 在 `vpn-sg` 上跑过（结果见 as-built §2.1）；🔶 2026-12-03 补的自动重启与 Hysteria 钉版尚未在新节点上跑过 |
| `feishu-notify.sh` + `_py/` | 飞书**应用**出口（只读自检 / 列会话 / 反查 open_id / 发文本 / 发卡片） | ✅ 用应用「胖猫」实测 `--bot-info`、`--list-chats`（16 个群）、`--whoami`（按手机号反查到用户 open_id；按企业邮箱查不到 user_id）；本机发送路径未跑 |
| `fleet.example.json` | ~~模板~~ | ❌ 已删（D7 之后 `fleet.json` 本身入库，模板没有存在的理由） |

---

## 3 · 凭据（`.secrets.env`，gitignored，chmod 600）

```bash
set -a; source infra/fleet/.secrets.env; set +a
```

| 变量 | 谁用 | 说明 |
|---|---|---|
| `STATIC_IP` / `SS_*` / `REALITY_*` / `CDN_*` | `gen-subscription.py` | 美国侧（无前缀），沿用 Proxy_Skill 的规范名 |
| `JP_*` / `SG_*` | 同上 | 日本 / 新加坡侧（`secrets_prefix` 在 `fleet.json` 里声明）。`JP_HY2_*` 2026-09-05 从生成产物回填（Proxy_Skill 的 `.secrets-*.env` 里本来没有） |
| `DEVICE_TOKEN_<ID>` ×6 | `publish-subscription.sh` | **每台设备一个** —— 为的是吊销（丢一台不影响其余五台），不是计费 |
| `NODE_TOKEN_<HOST>` ×3 | `publish-subscription.sh` / `healthcheck-install.sh` | 只允许 `POST /ingest` 与 `GET /fleet`；经 `LoadCredential` 进节点，不进 unit |
| `ADMIN_TOKEN` | `daily-report.py`、Worker `/admin/*` | 已 `wrangler secret put` |
| `FLEET_INGEST_URL` | `healthcheck-install.sh`、`daily-report.py` | `https://sub.telloria.com`（D5）。三台节点的 `/etc/fleet/healthcheck.env` 已于 2026-09-05 重装到这个地址 |
| `FEISHU_APP_ID` / `FEISHU_APP_SECRET` | Worker（`wrangler secret put`，已放）、`feishu-notify.sh`、`daily-report.py --send` | 应用「胖猫」，用户 2026-09-05 指定为主通道。⚠️ Secret 在对话中明文出现过，稳定后重置 |
| `FEISHU_RECEIVE_ID` / `FEISHU_RECEIVE_ID_TYPE` | Worker（已放）、`daily-report.py --send` | ✅ 2026-12-03 起（用户当日要求）：飞书群「VPN客服」的 `chat_id`，`FEISHU_RECEIVE_ID_TYPE=chat_id`，Worker secret 已同日换好；值不进仓库。⚠️ 日报卡片含节点 IP，群成员都看得到，代码不校验收件会话。此前（2026-09-05 起）是用户本人 `open_id`（`--whoami` 按手机号反查）私聊 |
| `FEISHU_WEBHOOK_URL` / `FEISHU_WEBHOOK_SECRET` | 备选通道 | 不配也行 |

---

## 4 · 日常操作

```bash
# 换 IP / 加节点：改 fleet.json → 隔离脚本绿 → 发布
./infra/scripts/verify-isolation.sh
./infra/fleet/publish-subscription.sh            # 客户端在 ≤15 min 内拿到（provider interval 900 s）

# 吊销一台设备 / 看 KV
./infra/fleet/publish-subscription.sh --revoke iphone
./infra/fleet/publish-subscription.sh --list

# 新节点装机 + 巡检
./infra/fleet/create-vpn-node.sh --node vpn-xx --region … --zone … --machine-type e2-small --network-tier STANDARD --auto-pick --dry-run
# …（真实执行去掉 --dry-run）… 然后 setup-vpn-node.sh（用法在文件头）
./infra/fleet/healthcheck-install.sh vpn-xx

# 日报
./infra/fleet/daily-report.py --preview          # 看 Worker 渲染好的今日卡片
./infra/fleet/daily-report.py --send             # 手动补发一次（需 FEISHU_APP_ID/SECRET + FEISHU_RECEIVE_ID）
curl -H "Authorization: Bearer $ADMIN_TOKEN" "$FLEET_INGEST_URL/admin/usage"   # 月度用量差分
```

订阅地址：`https://sub.telloria.com/p/<DEVICE_TOKEN>/{mihomo-provider.yaml | clash.yaml | singbox.json | base64.txt}`。
`clash.yaml` 里的 provider URL 与 rule-provider URL 由 Worker 按请求替换成你的 token，四种产物 KV 里只存一份。

---

## 5 · 代价

> ⚠️ 这一选择的代价，必须留在记录里而不是被措辞掩盖：
>
> 1. **本目录复制了一份 `infra/node/` 的守卫逻辑，而不是抽公共库。** 理由与 `infra/node/README.md` §8 代价第 2 条相同
>    （`setup-*.sh` 从 stdin 灌进 `sudo bash -s`，必须自包含），代价是**改守卫逻辑要改两个目录，而它们会悄悄分叉**——
>    2026-09-05 已经分叉了一处：本目录的 `fw_ensure` 改成 JSON 读取 + 读不到就 die，`infra/node/` 的没改。
> 2. **workers.dev 子域名叫 `oratisoratisoratisoratis`。** 交互式注册脚本把名字重复输入了四次。D5 之后正式地址是 `sub.telloria.com`，
>    workers.dev 只剩发布验证用途；要改名在 Cloudflare 后台改，不再影响任何配置。
> 3. **日报的正式渲染在 Worker（JS）里，`daily-report.py --source nodes` 另有一份精简版（Python）。** 两份会漂移；精简版没有月度差分。
> 4. **月度用量靠节点 `tx_bytes` 差分，不是账单。** 重启会多算一个样本间隔；与计费字节不是同一口径。它是方向盘不是账本。
> 5. **停机窗口没有看门狗。** 2026-09-05 `vpn-jp` 的 stop → 换 SA → start 序列在 stop 之后被 gcloud 连接中断打断，
>    **09:44 到 15:17 无人重启，约 5.5 h 不可用**。教训：改现役节点的序列必须是一个带重试 / 回滚的脚本，不能是逐条手敲的 gcloud。
> 6. **`create-vpn-node.sh` 第一次真实执行被自己的读规则误判拦住**（网络抖动 → `denied` 读成空串 → 判「不符」）。已改成读不到就 die。

## 6 · 这次没有解决的

- [x] ~~🔴 **飞书收件会话未定**~~ ✅ 2026-09-05 15:53 CST：用户本人 `open_id` 私聊，首条真实日报发送成功（Worker `/admin/report/send`，code 0）。cron 从明天 08:37 CST 起自动发。
- [x] ~~🔴 **订阅域名未定**~~ ✅ 2026-09-05：`sub.telloria.com`（用户指定）绑为 Worker 自定义域，`curl` 验头 200，公告伪节点名已写域名，三台节点上报地址已切换。⚠️ **大陆可达性需真机**：本机在代理后，测不出。
- [ ] 🔴 **真机客户端一次都没加载**：Clash Verge Rev（provider 热更新）、Shadowrocket（`base64.txt` + `profile-update-interval` 行为）。
- [ ] `vpn-us` 升 `e2-small` 后的 4 轮交叉测未做（ADR 0017 §8 代价 2 的复审判据）。
- [ ] `vpn-sg` 的入向路由与 Standard/Premium 对照未做。
- [ ] App Secret 未重置。
- [ ] Flow Logs → BigQuery sink 未建；「$ 实收 MTD」没有落点。

## 7 · 2026-09-30 维护记录

日报待办「三台有内核更新待重启」（6.1.0-53 已装、跑 -52，积压约 3 周）。本次处理：

- **逐台重启**：`vpn-sg`（用户手动）→ `vpn-us`（09:19 CST，45 s 回来）→ `vpn-jp`（09:21 CST，60 s 回来）。每台验收 boot_id 变、`reboot-required` 消失、unit 全 active、443 在听、互探全通，并手动触发一次 healthcheck；Worker `/admin/report` 已无待办。
- **自动重启**：三台开 unattended-upgrades `Automatic-Reboot`，时刻取 `fleet.json nodes[].auto_reboot_utc`，错峰 20 min（jp 19:05 / sg 19:25 / us 19:45 UTC ≈ 03:05–03:45 CST），不再同时掉线。新节点由 `setup-vpn-node.sh` 的必填参数 `AUTO_REBOOT_TIME` 装上（#56 起；本条维护原先加的可选 `AUTO_REBOOT_UTC` 已被它取代）。
- **vpn-jp swap**：e2-micro 4 服务 ~100 连接，内存 87%、可用 146 MiB、无 swap。已加 1 GiB `/swapfile` + `vm.swappiness=10`（与 vpn-us 一致）；`setup-vpn-node.sh` 同步加兜底。
- **exim4**：绑 `::1` 失败写 paniclog，cron 每天 00:00 报 ALERT（vpn-us）。三台 `dc_local_interfaces` 改为只听 `127.0.0.1`，paniclog 清空。
- **apt**：三台 google-guest-agent / osconfig / oslogin / cloud-cli 升到最新（unattended-upgrades 只管 Debian 源，这些会继续落后，靠例行维护补）。
- **`daily-report.py`**：Worker 对 Python-urllib 默认 UA 回 403，`--preview` 本机路径坏了；已加显式 User-Agent，重验通过。
