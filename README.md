# awesome-m5stack-dial

EspHub projects and firmware examples for **M5Stack Dial** (`m5stack/dial`).

## Supported Boards

| Board ID | Model | SoC | Flash | `m5_board_id` |
|---|---|---|---|---|
| `m5stack/dial` | M5Stack Dial | `esp32s3` | 8 MB (Quad) | `12` |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `display-shapes` | Dial Display Shapes | `m5stack/dial` | `61224c43-e1db-49c8-b5ac-8fdf67ef4233` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```
