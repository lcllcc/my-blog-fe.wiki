Welcome to the my-blog-fe wiki!
# 博客技术方案设计
## 数据模型设计
**数据库表的所有字段都不允许为null，必须有create_time、update_time两个时间戳类型字段**
### 用户表
| 字段 | 类型 | 说明 | 
| - | - | - |
| id | bigint | 自增主键 |
| user_name | varchar(64)| 用户名称 |
| password | varchar(256) | 密码（密文存储） |
### 文章表
| 字段 | 类型 | 说明 | 
| - | - | - |
| id | bigint | 自增主键 |
| user_id | bigint | 用户id |
| title | varchar(128) | 标题 |
| content | mediumtext | 内容 |
| cover_image | varchar(256) | 封面图url |
| status | tinyint(4) | 状态 |
| description | varchar(256) | 描述 |
| keywords | varchar(256) | 关键字 |
| allowed_comment | tinyint(1) | 是否开启评论 |
| token | varchar(256) | 文章私密访问时的密钥 | 
### 评论表
| 字段 | 类型 | 说明 | 
| - | - | - |
| title | varchar(128) | 标题 |
### 标签表
### 文章-标签关联表
### 收藏表
