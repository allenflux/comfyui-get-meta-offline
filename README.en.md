# Get Meta

[简体中文](README.md) · English

## About

Extract prompts, workflows and typed parameter values from generated images and reuse them in another graph.

**Features**

- Extract prompts and workflow data from images
- Query integer, floating-point, text or Boolean fields
- Read dropdown selections or retrieve several values together

<a name="catalog"></a>

[Browse all 8 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Reuse a seed from an image</summary>

1. Load an image with metadata.
2. Locate the original workflow field.
3. Read the seed as an integer.
4. Reuse it in a new sampler.

Nodes · [Get Workflow from Image](docs-en/ports-01.md#node-8) · [Get Int from Image](docs-en/ports-01.md#node-4)

![Reuse a seed from an image (Chinese diagram)](docs-cn/art/workflow.svg)

![Get Workflow from Image wiring diagram](docs-cn/art/node-008.svg)

</details>

<details>
<summary>Fallback for missing metadata</summary>

The metadata query uses `True` as the fallback when the `synthetic` field is missing.

Example node · [Get Boolean from Image](docs-en/ports-01.md#node-1)

![Fallback for missing metadata](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

[Fallback for missing metadata · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/037-metadata-default.json)

The preview should contain `True`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-get-meta-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Get Int from Image`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
