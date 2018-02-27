# 编写配置文件

AutoRemove-Torrents利用配置文件来保存删种策略。因此，为了让脚本程序按照你的想法去工作，了解如何编写配置文件是很有必要的。

## 语言
`YAML`。YAML是一个可读性高，用来表达数据序列的格式。

## 默认搜索路径
`./config.yml`。通过 `-c` 或 `--conf` 参数，可以自己指定配置文件的路径。

## 配置文件结构
```YAML
# 第一个任务
task1:                         # 任务名称
  # 登录信息
  client: qbittorrent          # 客户端类型
  host: http://127.0.0.1:8080  # WebUI地址
  username: admin              # 登录用户名
  password: adminadmin         # 登录密码
  # 删种策略
  strategies:
    strategy1:                 # 策略名称
      all_categories: true     # 本策略对所有种子标签生效
      all_trackers: true       # 本策略对所有Tracker生效
      ratio: 3                 # 分享率上限
      delete_data: true        # 同时删除数据

# 第二个任务
task2:                         # 任务名称
  client: transmission         # 客户端类型
  host: http://127.0.0.1:9091  # WebUI地址
  username: transmission       # 登录用户名
  password: transmission       # 登录密码
  strategies:
    strategy1:                 # 策略名称
      categories:              # 本策略针对的种子标签
        - IPT
      ratio: 1                 # 分享率上限
      seeding_time: 1209600    # 做种时间上限
      delete_data: true        # 同时删除数据
    strategy2:                 # 策略名称
      all_categories: true     # 本种子对所有种子标签生效
      excluded_categories:     # 排除的种子标签
        - IPT
      seeding_time: 259200     # 做种时间上限
      delete_data: true        # 同时删除数据
```
显然，一个配置文件可以设置多个任务，每个任务对应一个不同的客户端。每个任务块的结构如下：

### 任务名称
任务名称只要起一个自己喜欢的名字即可。任务名称的左边不要有空格，以表示一个任务对象的开始。
### 登录信息
登录信息包括客户端类型、主机地址、用户名和密码，用于登录客户端的WebUI界面。
### 删种策略
删种策略通过键名 strategies 引出，以表示后面的内容为删种策略。针对不同分类、不同Tracker的种子，一个任务可以有多个删种策略，分别对不同的种子进行管理。