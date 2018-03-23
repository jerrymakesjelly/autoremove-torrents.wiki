# Auto Remove Torrents Wiki

## 目录
* [如何编写配置文件](#如何编写配置文件)

## 如何编写配置文件

该脚本使用YAML语言作为配置文件的语言。YAML语言结构清晰，我认为它比JSON更友好，也更易于学习。

请看下面的例子，这是一个任务块。一个任务块可以分成3部分：

```YAML
# 一个任务块
my_task: # 第一部分：任务名称
  # 第二部分：登录信息
  client: qtortorrent
  host: http://127.0.0.1:9091
  username: admin
  password: adminadmin
  # 第三部分：策略块（删除条件）
  strategies:
    strategy1: # 第1部分：策略名称
      # 第2部分：过滤器
      categories:
        - IPT
      # 第3部分：删除条件
      ratio: 1
      seeding_time: 1209600
      delete_data: true
    strategy2:
      all_categories: true
      excluded_categories:
        - IPT
      seeding_time: 259200
      delete_data: true
    # 这里可以添加更多策略

# 这里可以添加更多任务
```

当然，配置文件可以包含多个任务块，并且每个任务块可以包含多个策略块。每个任务块代表一个BT客户端，每个策略块代表一种种子。

### 第一部分：任务名称
给任务取一个名字。**注意**左侧不能有空格。

### 第二部分：登录信息
该脚本借助于客户端的 WebUI 工作，所以这部分填写的是 WebUI 的登录信息。
* *client*：客户端类型。目前支持qbittorrent/transmission/μTorrent。
* *host*：WebUI的访问地址。该地址必须指明一个套接字（http://或https://）。
* *username*：WebUI的用户名。
* *password*：WebUI的密码。

### 第三部分：策略块
这个部分是策略块。每个策略块也可以分为3个部分。

#### 第1部分：策略名称
取个名字。

#### 第2部分：过滤器
过滤器用于选择删除条件会对哪些种子有效，而其它种子不受删除条件的影响。
* *all_trackers*/*all_categories*：选择所有的Tracker或分类。
* *categories*：选择这些分类的种子。
* *excluded_categories*：排除这些分类的种子。
* *trackers*：选择这些Tracker的种子。
* *excluded_trackers*：排除这些Tracker的种子。

每个过滤器的结果都是一个种子的集合。**注意**如果*categories*和*trackers*过滤器同时存在，则脚本会取这两个集合的交集，并减去*excluded_categories*集合和*excluded_trackers*集合。

#### 第三部分：删除条件
有4个删除条件。 **注意**只要上述选择的种子满足这些条件之一，它就会被删除。

* *ratio*：分享率上限。
* *create_time*：种子从添加到客户端到现在所经过的时间，以秒为单位。在这里设置一个添加时间的上限，当种子在客户端中存活时间超过此上限后，种子会被直接删除（不管种子现在正处于哪种状态）。
* *seeding_time*：最长做种时间。
* *seed_size*：计算上述选择的种子的总大小。如果总大小超过限制，一部分种子会被删除。需要设置以下两个属性。
   - *limit*：总大小限制，以GiB为单位。
   - *action*：确定哪部分种子将被删除。可以是以下值：

    | 值                 | 说明                     |
    | ------------------ | ------------------------ |
    | remove-old-seeds   | 尽量删除旧的种子。       |
    | remove-new-seeds   | 尽量删除新的种子。       |
    | remove-big-seeds   | 尽量删除体积大的种子。   |
    | remove-small-seeds | 尽量删除体积小的种子。   |

#### 删除数据
确定是否在删除种子时同时删除数据。如果此字段未指定，则默认值为false。