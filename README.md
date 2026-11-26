# 压缩事件日志的墓碑保留与订阅重建

pos 为同主题原日志运输位置。rev 为键上的业务修订。消费者 mode 为 full 或 state。replace_view 是报告对自己本地索引执行完整替换的实际回执。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **put**　topic/pos/key/rev 含 value，tomb=true 表示删除。
- **sub**　name/topic/mode/from 与 until，从 from 之后消费；until 为保留承诺截止。
- **poll**　name 尝试领取 batch。 batch 为关联该次已领取内容的标识，使用旧标识请求重领。
- **ack**　name/batch 确认实际接受。
- **compact**　topic 申请按 through 压缩。
- **bootstrap**　name/id 请求创建完整状态视图，expires 是领取期限。
- **replace_view**　name/id 确认完成替换；cut 为实际采用的快照截点。
- **clock**　推进秒点。
- **inspect**　查 name 或 topic。
- **restart**　代理重启。

## 示例

- full-reader-blocks-tombstone-retirement.jsonl
- new-write-after-bootstrap-cut.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
