# 断电后的纸票核认与柜台续办

设备联调使用 Node.js 22.23.4 与标准库。运行 `npm test` 检查 TCP 设备传输。启动本机接收端后，用 `node lab/replay.mjs <端口> fixtures/device-events.jsonl` 连接设备并发送模拟观测。

`fixtures/inventory.json` 给出现场与设备配置。联调脚本支持同一时段多路连接。报文共同字段为 device、boot、seq 和 tick_ms，分别表示设备、开机代号、序号和本机时钟。hello 携带本次连接所知的时钟误差，不表示一次新的开机。expect 动作按 match 中的标量字段等待一条接收端发来的 JSON 回复。其余动作分别为 open、send 和 close，发送原始来件。

## 设备报文

paper-feed 的 travel_mm 是本卷传感器累计值，换卷重置。cut 中 edge 表示切刀经过的一侧位置，旧机不记录工单号；beam 的 blocked 和 clear 分别表示出纸口遮挡及恢复。新机 paper-slot 回报卷代、票码和当前位置。票面码与顺位号是不同字段。模拟台架只传输设备观测，不生成顺位。
