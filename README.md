# 电子提货凭据的占用、转让与换正本

口岸预约和承运人签发正本用的合成联调资料。承运人事实与机构代表登记分别由各自系统出具。

## 数据接口

各来源用 UTF-8 的 JSON 数组交付，各文件保留来源自己的标识。索引给出各路资料的归属。逗号连接的字段表示同一记录中的多项取值，`null` 表示来源没有提供相应信息。时间字段采用索引所列起点后的分钟数；事件先后按相关来源给出的时刻理解，数组位置仅用于陈列。所有人员、机构和业务编号仅供本地演练。
字段名用原系统的英文约定。请求状态以各端交付的原始记录为准，包含证据引用的字段并非可用凭据。

| 文件 | 来源 | 约定 |
| --- | --- | --- |
| `representatives.json` | 合作机构 | permits 是发起、承接或预约的机构授权，zone 是业务口岸。 |
| `originals.json` | 承运签发处 | id 在 issuer 范围唯一，previous 指承运人开出的前一正本；签发时刻不同于接收时刻。 |
| `bids.json` | 机构办理台 | offer_ref 对应交接意向号，content_ref 识别双方看到的交接内容，requested_holder 指意向的接收机构。 |
| `carrier_receipts.json` | 承运作业台 | fact 是承运人观察到的事实；文档号与签发方共同引用正本。 |
| `pickup_intents.json` | 承运预约入口 | applicant 采用合作机构代表引用，reservation 可指预约或明示空。 |

## 本地运行

使用 Python 3.11 标准库。启动只读资料服务后可查看各来源当前准备好的输入文件：

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory feeds
```

资料目录为 `http://127.0.0.1:8765/index.json`。

```sh
python3 -m unittest discover -s tests -v
```

测试核对演练资料的字段、索引及来源间的引用。
