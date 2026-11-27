# 增材制造的板上恢复与零件交接

fixtures/equipment.json 登记本地试验台设备和业务资料。fixtures/shift.ndjson 是合成班次消息，消息中的实物编号只用于演练。无需连接现场控制器。

## 班次资料

登记的板上单元坐标以 NW、SE 确定的矩形作参考，尺寸单位 mm。单元边界共用时只计入实际覆盖有面积的那一侧。alignment 的两处标记检测坐标在机器系，方向以标记身份顺序为准，测量误差上界记在设备资料。机器消息的 cells 是以该次装板读回的加工区名称，带 footprint 的消息额外提供机器系内实际扫过的矩形。layers 给出每件要完成的层，seams 是允许从其后接续的完工层，支撑关系以 support 值登记。
lay_readback 是实际铺料，layer_preview 是界面预览，scan_report 是设备保存的实扫记录。scan_report 含 boot 与 action，同一物理板复装有新的 mount。surface 的 partial、unreadable、complete 分别是局部完成、无法读出、可确认完成。removed 和 received 是实际拆下与后处理接收记录，早于其出现的申请不表示动作发生。

## 读取与回放

使用 Python 3.11 或更新版本，依赖均为标准库。在仓库根目录执行 `python -m unittest -v` 检查资料引用、两段读取及设备回环重连。执行 `python wire.py inspect` 查看当前输入涉及的设备和消息数。`python wire.py serve` 在 127.0.0.1:9040 提供本机回放，可用 --port 改端口和 --capture 指定外发消息记录。回放入口用 --trace 指定另一份兼容的班次文件，参数放在动作名之前。

每行 UTF-8 JSON 含 offset、peer、kind、body。offset 自 0 起连续递增，表示回放接收顺序。设备正文保留自己的观测时刻、动作号或参考读点，可能晚到或重传。行偏移可用于重新接续读取。

回放端接受逐行 JSON 请求。`read` 的请求字段是 op、from、limit，回复中的 events 是对应的连续消息片段。读取超出已有范围时返回空数组。`write` 的请求带 message，其内有 peer 和 body。工具将外发信封原样记到捕获文件，返回 recorded。这个回执来自本地记录器，设备的接收、读回及动作来自各自的设备消息。每次连接可执行多条请求。
