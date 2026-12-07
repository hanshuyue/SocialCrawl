# SocialCrawl

多平台公开信息与社媒爬虫代码库（基于 `MediaCrawler` 与自定义采集适配层整理）。

## 目录结构

- `MediaCrawler/`：多平台爬虫引擎源码（支持抖音 `dy`、微博 `wb`、贴吧 `tieba`、小红书 `xhs` 等；使用请遵守 `MediaCrawler/LICENSE` 许可条款）。
- `scripts/collector/`：独立浏览器隔离启动、人工登录校验、四平台翻页/属地/时间过滤适配与本地任务调度服务：
  - `run.py`：独立浏览器配置隔离启动入口（禁用 CDP 复用日常浏览器）
  - `manual_login.py`：人工登录、Cookie 校验与会话状态探活
  - `platform_adapters.py`：抖音/微博/贴吧/小红书搜索翻页、属地过滤与风控兜底适配
  - `xhs_progress.py`：小红书采集进度与事件解析
  - `network_config.py`：失效本机代理自动检测与清理
  - `server.ts`：Node/Vite 侧任务调度、实时日志与结果落盘服务
  - `test_*.py`：Python 侧单元测试
- `scripts/setup-opinion-crawler.ps1`：一键初始化脚本参考（`uv` + Python 3.11 + Playwright Chromium）。
- `src/`：`server.ts` 依赖的类型定义、过滤校验引擎与前端采集客户端及单元测试。
- `docs/`：接入架构说明（`舆情采集接入.md`）与 CLI 参数说明（`collector-cli-help.txt`）。

## 快速开始

```powershell
cd MediaCrawler
uv sync --python 3.11
uv run playwright install chromium
```

安装完成后即可参考 `MediaCrawler/README.md` 或 `docs/舆情采集接入.md` 启动采集。
