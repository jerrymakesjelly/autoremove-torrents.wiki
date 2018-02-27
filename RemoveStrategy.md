# 删种策略

一个完整的删种策略例子如下：
```YAML
  # 筛选种子
  all_categories: false
  categories:
    - Category1
    - Category2
    - ...
    - CategoryN
  excluded_categories:
    - CategoryA
    - CategoryB
    - ...
  all_trackers: false
  trackers:
    - tracker1.com
    - tracker2.com
    - ...
    - trackerN.com
  excluded_trackers:
    - trackerA.com
    - trackerB.com
    - ...
  # 配置删种条件
  # ……
```
## 筛选种子
筛选种子用于配置该删种策略对哪一部分种子生效。

如果同时设置了 `categories` 和 `trackers`，则种子的标签和Tracker需要同时存在于这两个列表中才会生效。
### 标签
#### all_categories
所有种子标签。如果这项为 `true`，则这个删种策略对所有的种子标签都有效。事实上该属性不需要单独设置，如果存在 `categories`，`all_categories` 会自动认为是 `false`，否则为 `true`。
#### categories
种子标签。该删种策略对这些标签的种子有效，每行一个。
#### excluded_categories
排除的种子标签。该删种策略对这些标签的种子无效，从而这部分种子不会因为这个删种策略而被删除，每行一个。

*注意：Transmission客户端不支持标签，所以上面的设置不会生效。*
### Tracker
#### all_trackers
所有Tracker。如果这项为 `true`，则这个删种策略对所有的Tracker都有效。同 `all_categories`，本项属性也不需要单独设置。
#### trackers
Tracker。该删种策略对这些Tracker的种子有效，每行一个。

**注意**：此处只需填写Tracker的主机名，无需填写完整地址。
#### excluded_trackers
排除的Tracker。该删种策略对这些Tracker的种子无效，每行一个。

## 配置删种条件
删种条件决定了由上文筛选出来的种子在什么时候会被删除。多个删种条件之间为**逻辑或**关系，即只要种子的某个属性符合任意一个删种条件，该种子就会被删除。

比如下面的例子：
```YAML
  strategies:
    strategy1:                 # 策略名称
      categories:              # 本策略针对的种子标签
        - IPT
      ratio: 1                 # 分享率上限
      seeding_time: 1209600    # 做种时间上限
      delete_data: true        # 同时删除数据
    strategy2:                 # 策略名称
      all_categories: true     # 本种子对所有种子类别生效
      excluded_categories:     # 排除的种子类别
        - IPT
      seeding_time: 259200     # 做种时间上限
      delete_data: true        # 同时删除数据
```
`strategy1`的含义：对于标签为IPT的种子，当分享率超过1**或**做种时间超过1209600秒（2周）时就会被删除；未删除的种子的分享率未超过1**且**做种时间未超过2周。

`strategy2`的含义：除了标签为IPT的所有种子，当做种时间超过259200秒（3天）时就会被删除；未删除的种子的做种时间未超过3天。