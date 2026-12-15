# Get Meta

简体中文 · [English](README.en.md)

## 简介

从图片中读取随图保存的生成提示和工作流数据。

**主要功能**

- 从图片中提取提示词与工作流数据
- 按字段查询整数、浮点数、文本或布尔值
- 支持单独读取下拉选项与多项参数

<a name="catalog"></a>

[查看全部 8 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>从图片中读取并复用种子</summary>

从带工作流信息的图片中找到原采样器的种子字段，按整数读出后直接接入新采样器。也能按字段类型提取浮点数、文本或布尔值。

相关节点　[Get Workflow from Image](docs-cn/ports-01.md#node-8) · [Get Int from Image](docs-cn/ports-01.md#node-4)

![从图片中读取并复用种子](docs-cn/art/workflow.svg)

![Get Workflow from Image 接线图](docs-cn/art/node-008.svg)

</details>

<details>
<summary>缺失字段的默认值</summary>

在纯色图中查询 `synthetic` 字段，缺失时采用布尔默认值 `True`。

示例节点　[Get Boolean from Image](docs-cn/ports-01.md#node-1)

![缺失字段的默认值](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

[缺失字段的默认值 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/037-metadata-default.json)

预览文本应包含 `True`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-get-meta-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Get Int from Image`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-get-meta-offline

Offline-ready, memory-guarded repackaging of [comfyui-get-meta](https://github.com/shinich39/comfyui-get-meta) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
