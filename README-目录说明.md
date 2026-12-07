# 舆情爬虫代码导出包

本目录从「夏津县纪检监察」项目导出，包含底层 `MediaCrawler` 爬虫源码及项目自研的平台适配、人工登录隔离、本地采集调度服务和单元测试（已清理 `.venv`、`__pycache__`、`node_modules` 及个人登录会话目录，便于直接复用或重新安装依赖）。

## 目录结构

- `MediaCrawler/`：多平台爬虫引擎完整源码（支持抖音 `dy`、微博 `wb`、贴吧 `tieba`、小红书 `xhs` 等；注意遵循其自带 `LICENSE` 许可条款）。
- `scripts/collector/`：项目自研采集桥接与增强模块：
  - `run.py`：独立浏览器配置隔离启动入口（禁用 CDP 复用日常浏览器）
  - `manual_login.py`：人工登录、Cookie 校验与会话状态探活
  - `platform_adapters.py`：抖音/微博/贴吧/小红书搜索翻页、属地/时间过滤与风控兜底适配
  - `xhs_progress.py`：小红书采集进度与事件解析
  - `network_config.py`：失效本机代理自动清理
  - `server.ts`：Node/Vite 侧任务调度、实时日志与结果落盘服务
  - `test_*.py`：Python 侧单元测试
- `scripts/setup-opinion-crawler.ps1`：一键初始化脚本参考（`uv` + Python 3.11 + Playwright Chromium）。
- `src/`：`server.ts` 依赖的类型定义、过滤校验引擎与前端采集客户端：
  - `src/types/opinion-collection.ts`
  - `src/engines/opinion-collection.ts`、`src/engines/opinion-relevance.ts` 及对应单元测试
  - `src/app/opinionCollector.ts` 及单元测试
- `docs/`：
  - `舆情采集接入.md`：完整架构与接入说明
  - `collector-cli-help.txt`：命令行参数说明

## 快速重建运行环境（MediaCrawler）

```powershell
cd MediaCrawler
uv sync --python 3.11
uv run playwright install chromium
```

安装完成后即可按 `MediaCrawler/README.md` 直接运行 `uv run main.py ...`，或结合 `scripts/collector/run.py`、`scripts/collector/server.ts` 二次集成。
