# threshold-0-28 超参数训练矩阵

固定数据集：`/root/autodl-tmp/fluxgym/datasets/threshold-0-28`

固定参数：

- `resolution=512`
- `batch_size=8`
- `gradient_accumulation_steps=1`
- `optimizer=adamw8bit`
- `loss_type=l2`

## 第一轮粗搜索

| 编号 | learning_rate | network_dim | network_alpha | epochs |
|---|---:|---:|---:|---:|
| 1 | `1e-4` | 8 | 8 | 8 |
| 2 | `2e-4` | 8 | 8 | 8 |
| 3 | `4e-4` | 8 | 8 | 8 |
| 4 | `2e-4` | 16 | 16 | 8 |
| 5 | `2e-4` | 32 | 16 | 8 |
| 6 | `2e-4` | 16 | 16 | 8 |


