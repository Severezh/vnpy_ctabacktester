# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

VeighNa（vnpy）框架的CTA策略回测插件模块，提供图形化的数据下载、历史回测和参数优化功能。Python 3.10+，GUI基于PySide6 + pyqtgraph。

## 常用命令

```bash
# 安装
pip install .

# 代码检查
ruff check .

# 类型检查
mypy vnpy_ctabacktester

# 构建
uv build

# 国际化：提取字符串 → .pot，编译 .po → .mo
vnpy_ctabacktester/locale/generate_pot.bat
vnpy_ctabacktester/locale/generate_mo.bat
```

无测试套件，CI仅运行 ruff + mypy + uv build。

## 架构

本项目是VeighNa的`BaseApp`插件，通过`CtaBacktesterApp`注册到主引擎。

**核心模块：**

- `engine.py` — `BacktesterEngine`：所有业务逻辑（策略加载、回测执行、穷举/遗传算法优化、数据下载），耗时操作在后台线程中运行
- `ui/widget.py` — `BacktesterManager`：Qt GUI主界面（~1700行），通过`EventEngine`监听引擎事件更新界面
- `locale/` — gettext国际化，`build_hook.py`在wheel构建时自动编译.mo文件

**事件驱动通信：** 引擎通过`EventEngine`发布事件（`eBacktesterLog`/`eBacktesterBacktestingFinished`/`eBacktesterOptimizationFinished`），UI层订阅并响应。

**策略加载：** 引擎从`vnpy_ctastrategy`和用户本地`strategies/`目录加载CTA策略类。

## 代码规范

- ruff规则：B, E, F, UP, W（忽略E501长行）
- mypy严格模式：禁止untyped定义，要求完整类型标注
- 目标Python版本：3.10（类型语法使用`X | Y`联合类型）
- 国际化：所有用户可见字符串使用`_()`包裹
