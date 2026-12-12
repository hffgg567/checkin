# 雨云 + 海绵科创 自动签到

每天自动完成两个平台的签到任务，并把结果推送到手机：

| 平台 | 网站 | 方式 | 需要的凭据 |
|------|------|------|-----------|
| 雨云 | rainyun.com | Selenium 有头浏览器模拟真人，自动过 Cap(PoW) 验证码 | 登录邮箱 + 密码 |
| 海绵科创(海绵联机) | yunmc.vip | 邮箱密码登录 → 积分商城签到接口 | 邮箱 + 密码 |

推送渠道（配了哪个发哪个）：**Bark / Server酱 / PushPlus / Telegram**

## 快速开始

### 1. 配置 Secrets（GitHub Actions）

仓库 Settings → Secrets and variables → Actions → New repository secret：

| Secret 名 | 说明 |
|-----------|------|
| `RAINYUN_USERNAME` | 雨云登录邮箱（多账号用 `\|` 分隔） |
| `RAINYUN_PASSWORD` | 雨云密码（多账号用 `\|` 分隔，与邮箱一一对应） |
| `HMC_EMAIL` | 海绵科创邮箱 |
| `HMC_PASSWORD` | 海绵科创密码 |
| `BARK_URL` / `SERVERCHAN_KEY` / `PUSHPLUS_TOKEN` / `TELEGRAM_BOT_TOKEN`+`TELEGRAM_CHAT_ID` | 推送渠道，任选 |

每天北京时间 **08:10** 和 **20:10** 各触发一次（幂等，已签到自动跳过），可在 Actions → 每日签到 → Run workflow 手动触发。

### 2. 本地运行

```bash
pip install -r requirements.txt
# Linux 下需安装浏览器: sudo apt-get install -y chromium chromium-driver xvfb
xvfb-run -a -s "-screen 0 1280x1024x24" python checkin.py   # Linux
python checkin.py                                            # Windows/Mac 有桌面环境
python checkin.py --platform hmc                             # 只签海绵科创
python checkin.py --no-notify                                # 本次不推送
```

凭据也可放 `config.json`（参考 `config.example.json`），环境变量优先。

## 为什么雨云改用浏览器方案

雨云在 2026-11-27 将签到验证码从腾讯 TCaptcha 换成开源 **Cap（PoW）验证码**，2026-12-01 又改为**点击触发**，且会检测自动化浏览器特征。纯 API 提交 ticket 已完全失效（报 `10004 验证码校验失败`）。

因此雨云签到改用 Selenium 有头浏览器 + 干净模式（不注入 stealth/指纹脚本，让页面自带 Cap 组件自行过验），自动点击验证按钮，失败自动重试。签到器来自 [LeapYa/Rainyun-Qiandao v3.5](https://github.com/LeapYa/Rainyun-Qiandao)，请保留出处致谢。

GitHub Actions 属于海外 IP，雨云会拦截；签到器内置自动抓取国内免费代理绕过，直连可达时优先直连。单次签到通常 3~5 分钟。

## 结果说明

- ✅ 成功 / ⏭️ 跳过（今日已签到）/ ❌ 失败（附原因）
- 退出码：全部成功或跳过为 0，存在失败为 1（CI 标红提醒）
- 推送失败不影响签到退出码

## 目录结构

```
checkin/
├── checkin.py                     # 主程序（调度签到 + 推送）
├── rainyun_signer/                # 雨云 Selenium 签到器 (Rainyun-Qiandao v3.5)
├── requirements.txt
├── config.example.json
├── .github/workflows/checkin.yml  # 定时任务（含 Chromium/Xvfb 安装）
└── README.md
```
