# 种子大小策略
```YAML
    seed_size:
      limit: 500
      action: remove-old-seeds
```
计算指定标签和Tracker的种子的总大小，如果超出了上限，一部分种子会被删除，直到剩余的种子的总大小在上限以内。
## limit
种子总大小上限，单位是吉字节（GB）。
## action
种子总大小超出上限时要执行的操作，可以是以下值：

| 值                 | 描述                 |
| ------------------ | -------------------- |
| remove-old-seeds   | 尽量删除旧的种子。     |
| remove-new-seeds   | 尽量删除新的种子。     |
| remove-big-seeds   | 尽量删除体积大的种子。 |
| remove-small-seeds | 尽量删除体积小的种子。 |