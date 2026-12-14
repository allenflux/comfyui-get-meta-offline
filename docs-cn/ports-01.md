# comfyui-get-meta · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Get Boolean from Image](#node-1) | `GetBooleanFromImage` | 3 / 0 | `BOOLEAN` |
| [Get Combo from Image](#node-2) | `GetComboFromImage` | 3 / 0 | `*` |
| [Get Float from Image](#node-3) | `GetFloatFromImage` | 3 / 0 | `FLOAT` |
| [Get Int from Image](#node-4) | `GetIntFromImage` | 3 / 0 | `INT` |
| [Get Prompt from Image](#node-5) | `GetPromptFromImage` | 2 / 0 | `STRING` |
| [Get String from Image](#node-6) | `GetStringFromImage` | 3 / 0 | `STRING` |
| [Get Values from Image](#node-7) | `GetValuesFromImage` | 2 / 0 | `STRING` |
| [Get Workflow from Image](#node-8) | `GetWorkflowFromImage` | 2 / 0 | `STRING` |

<a name="node-1"></a>

### Get Boolean from Image

工作流标识 `GetBooleanFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Boolean from Image"]
    A["image · IMAGE<br/>query · STRING<br/>boolean · BOOLEAN"] -->|必填| N
    N -->|输出| Z["BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-2"></a>

### Get Combo from Image

工作流标识 `GetComboFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Combo from Image"]
    A["image · IMAGE<br/>query · STRING<br/>combo · STRING"] -->|必填| N
    N -->|输出| Z["COMBO · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `combo` | `STRING` | 文本 |
| 输出 1 | `COMBO` | `*` | 通配类型 |

<a name="node-3"></a>

### Get Float from Image

工作流标识 `GetFloatFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Float from Image"]
    A["image · IMAGE<br/>query · STRING<br/>float · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `float` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-4"></a>

### Get Int from Image

工作流标识 `GetIntFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Int from Image"]
    A["image · IMAGE<br/>query · STRING<br/>int · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `int` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-5"></a>

### Get Prompt from Image

工作流标识 `GetPromptFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Prompt from Image"]
    A["image · IMAGE<br/>prompt · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `prompt` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-6"></a>

### Get String from Image

工作流标识 `GetStringFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get String from Image"]
    A["image · IMAGE<br/>query · STRING<br/>string · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-7"></a>

### Get Values from Image

工作流标识 `GetValuesFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Values from Image"]
    A["image · IMAGE<br/>nodes · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `nodes` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-8"></a>

### Get Workflow from Image

工作流标识 `GetWorkflowFromImage`　·　菜单 `image`

```mermaid
flowchart LR
    N["Get Workflow from Image"]
    A["image · IMAGE<br/>workflow · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `workflow` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
