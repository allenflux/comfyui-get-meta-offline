# Get Meta · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `GetBooleanFromImage` · Menu `image`

![Get Boolean from Image · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `query` | `STRING` | Text |
| Required | `boolean` | `BOOLEAN` | Boolean |
| Output 1 | `BOOLEAN` | `BOOLEAN` | Boolean |

<a name="node-2"></a>

### Get Combo from Image

Workflow ID `GetComboFromImage` · Menu `image`

![Get Combo from Image · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `query` | `STRING` | Text |
| Required | `combo` | `STRING` | Text |
| Output 1 | `COMBO` | `*` | Wildcard |

<a name="node-3"></a>

### Get Float from Image

Workflow ID `GetFloatFromImage` · Menu `image`

![Get Float from Image · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `query` | `STRING` | Text |
| Required | `float` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-4"></a>

### Get Int from Image

Workflow ID `GetIntFromImage` · Menu `image`

![Get Int from Image · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `query` | `STRING` | Text |
| Required | `int` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-5"></a>

### Get Prompt from Image

Workflow ID `GetPromptFromImage` · Menu `image`

![Get Prompt from Image · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `prompt` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-6"></a>

### Get String from Image

Workflow ID `GetStringFromImage` · Menu `image`

![Get String from Image · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `query` | `STRING` | Text |
| Required | `string` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-7"></a>

### Get Values from Image

Workflow ID `GetValuesFromImage` · Menu `image`

![Get Values from Image · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `nodes` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-8"></a>

### Get Workflow from Image

Workflow ID `GetWorkflowFromImage` · Menu `image`

![Get Workflow from Image · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `workflow` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md)
