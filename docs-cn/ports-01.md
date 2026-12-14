# Get Meta · 接线图册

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

![Get Boolean from Image · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `boolean` | `BOOLEAN` | 布尔值 |
| 输出 1 | `BOOLEAN` | `BOOLEAN` | 布尔值 |

<a name="node-2"></a>

### Get Combo from Image

工作流标识 `GetComboFromImage`　·　菜单 `image`

![Get Combo from Image · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `combo` | `STRING` | 文本 |
| 输出 1 | `COMBO` | `*` | 通配类型 |

<a name="node-3"></a>

### Get Float from Image

工作流标识 `GetFloatFromImage`　·　菜单 `image`

![Get Float from Image · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `float` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-4"></a>

### Get Int from Image

工作流标识 `GetIntFromImage`　·　菜单 `image`

![Get Int from Image · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `int` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-5"></a>

### Get Prompt from Image

工作流标识 `GetPromptFromImage`　·　菜单 `image`

![Get Prompt from Image · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `prompt` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-6"></a>

### Get String from Image

工作流标识 `GetStringFromImage`　·　菜单 `image`

![Get String from Image · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `query` | `STRING` | 文本 |
| 必填 | `string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-7"></a>

### Get Values from Image

工作流标识 `GetValuesFromImage`　·　菜单 `image`

![Get Values from Image · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `nodes` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-8"></a>

### Get Workflow from Image

工作流标识 `GetWorkflowFromImage`　·　菜单 `image`

![Get Workflow from Image · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `workflow` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)
