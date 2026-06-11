# Project 2 Distance-Vector Routing 笔记

## 项目背景

本项目要求在 `simulator/dv_router.py` 中实现一个距离向量路由器 `DVRouter`。路由器只需要为主机目的地计算路由，不需要为其他路由器建立路由项。转发表 `self.table` 将目的主机映射到 `TableEntry(dst, port, latency, expire_time)`，其中 `port` 是下一跳所在的物理端口，`latency` 是从当前路由器到目的主机的总路径代价，`expire_time` 是该路由失效的时间点。

路由器通过 `self.ports` 维护本机端口到链路延迟的映射，通过 `self.send(packet, port=...)` 转发数据包，通过 `self.send_route(port, dst, latency)` 向邻居发送距离向量广告。框架会在定时器触发时调用 `expire_routes()` 和 `send_routes(force=True)`，在收到路由广告时调用 `handle_route_advertisement()`，在收到普通数据包时调用 `handle_data_packet()`。

## 各阶段要求汇总

### Stage 1: Installing Static Routes

为每个直连主机安装静态路由。`add_static_route(host, port)` 应在转发表中添加到该主机的表项，端口为主机连接端口，过期时间为 `FOREVER`，表示直连主机路由不会超时。

### Stage 2: Forwarding

实现数据包转发。`handle_data_packet(packet, in_port)` 收到普通数据包后，如果转发表中没有目的地址对应路由，应丢弃；如果路由代价大于等于 `INFINITY`，也应丢弃；否则从表项记录的端口转发。

### Stage 3: Sending Advertisements

实现周期性路由广告。`send_routes()` 需要把当前转发表中的所有目的地和对应代价通过所有端口发给邻居。该阶段可以暂时假设 `force=True` 且 `single_port=None`。

### Stage 4: Handling Advertisements

实现距离向量更新规则。收到邻居对目的地 `route_dst` 的广告后，候选路径代价为入端口链路代价加上邻居广告代价。以下情况应更新本地表项：目的地不存在；广告来自当前下一跳端口；候选路径严格优于当前路径。若候选路径与当前路径一样好，应保留当前路径以提高稳定性。更新后的过期时间为 `api.current_time() + ROUTE_TTL`。

### Stage 5: Handling Timeouts

实现路由过期处理。`expire_routes()` 需要遍历转发表，删除已经超过 `expire_time` 的动态路由。`FOREVER` 路由不应过期。可选地，在删除时输出日志。

### Stage 6: Split Horizon

在 `send_routes()` 中支持 split horizon。当 `SPLIT_HORIZON` 为 `True` 时，如果某条路由是从端口 `p` 学到的，就不再把这条路由从端口 `p` 广告回去，以避免两节点路由环路。

### Stage 7: Poison Reverse

在 `send_routes()` 中支持 poison reverse。当 `POISON_REVERSE` 为 `True` 时，如果某条路由是从端口 `p` 学到的，仍然从端口 `p` 广告该目的地，但代价广告为 `INFINITY`。`SPLIT_HORIZON` 和 `POISON_REVERSE` 不会同时启用。

### Stage 8: Counting to Infinity

限制数到无穷问题。`send_routes()` 在发送广告时，凡是大于 `INFINITY` 的代价都应按 `INFINITY` 发送，避免路由器在环路中无限增大路径代价。Stage 2 的转发逻辑也必须保证不会沿着 `INFINITY` 路由转发普通数据包。

### Stage 9: Poisoning Expired Routes

支持过期路由毒化。当 `POISON_EXPIRED` 为 `True` 时，`expire_routes()` 不再直接删除过期路由，而是将其替换为代价 `INFINITY` 的毒化路由，并将新过期时间设为 `api.current_time() + ROUTE_TTL`，使毒化信息能继续被周期性广告传播一段时间。当该标志为 `False` 时仍删除过期路由。

### Stage 10A: Incremental Triggered Updates

实现增量触发更新。`send_routes(force=False)` 只应向某端口发送与上一次对该端口发送内容不同的路由广告，因此需要在构造函数中维护类似 `history` 的历史广告记录。每次 `handle_route_advertisement()` 导致转发表更新时，应调用 `send_routes(force=False)` 触发增量广告。

### Stage 10B: Triggered Updates on Link Up/Down

实现链路事件触发更新。链路上线时，如果 `SEND_ON_LINK_UP` 为 `True`，应只向新端口发送完整路由广告，`send_routes()` 需要支持 `single_port` 参数。链路下线时，如果 `POISON_ON_LINK_DOWN` 为 `True`，应把所有使用该端口的路由替换为毒化路由并立即用 `force=False` 增量广告；如果该标志为 `False`，则删除所有使用该端口的路由。

## 当前实现过程说明

### Stage 1 实现

`add_static_route()` 先断言传入端口已经在 `self.ports` 中，随后向 `self.table` 写入一个 `TableEntry`。目的地为直连主机，端口为传入的 `port`，代价取 `self.ports.get_latency(port)`，过期时间设置为 `FOREVER`。

### Stage 2 实现

`handle_data_packet()` 从 `packet.dst` 取得目的地址。若目的地址存在于 `self.table`，并且该表项的 `latency < INFINITY`，就调用 `self.send(packet, self.table[dst].port)` 从对应端口转发。否则函数不做任何事，即丢弃数据包。

### Stage 3 实现

`send_routes()` 先取得所有端口 `self.ports.get_all_ports()` 和所有目的地 `list(self.table.keys())`，然后对每个端口、每个目的地发送一条路由广告。未触发 split horizon 或 poison reverse 的普通情况下，广告代价为当前表项的 `latency`。

Stage 10 重构后，原来的 Stage 3/6/7/8 分支实现被保留为注释，当前实际实现改为先根据 `single_port` 决定端口集合：若 `single_port is None`，使用所有端口；否则只使用 `[single_port]`。随后仍对端口和目的地做双重循环，但每条广告的具体代价交给 `get_advertised_latency(dst, port)` 统一计算。

### Stage 4 实现

`handle_route_advertisement()` 使用三个条件决定是否更新：目的地尚不存在；当前表项的端口就是收到广告的端口；经由该端口的新总代价更小。新总代价计算为 `self.ports.get_latency(port) + route_latency`。满足条件时写入新的 `TableEntry`，端口为广告入端口，过期时间为 `api.current_time() + self.ROUTE_TTL`。

这个实现等价于接受未知目的地、接受当前下一跳的更新、只接受严格更优的非当前下一跳路径，因此保留了相同代价时偏向当前路径的稳定性要求。

Stage 10A 重构后，表项真正更新完成后会立即调用 `self.send_routes(force=False)`，触发一次增量广告。未导致转发表更新的广告不会触发发送。

### Stage 5 实现

`expire_routes()` 遍历 `list(self.table.keys())`，避免遍历字典时直接修改字典。对每个表项，如果 `expire_time < api.current_time()`，则认为它已过期。当前代码已经合并了 Stage 9 的标志逻辑：当 `POISON_EXPIRED` 为 `False` 时，会 `pop` 删除该路由并记录日志；当该标志为 `True` 时，不删除而是毒化。

### Stage 6 实现

`send_routes()` 中先判断 `self.SPLIT_HORIZON`。如果启用 split horizon，只有当某条路由的下一跳端口不等于当前广告端口时，才调用 `send_route()` 发送该路由。这样不会把从某端口学来的路由原样广告回该端口。

Stage 10 重构后，split horizon 的判断移入 `get_advertised_latency(dst, port)`。如果 `SPLIT_HORIZON` 为 `True` 且 `self.table[dst].port == port`，该 helper 返回 `None`，`send_routes()` 收到 `None` 后跳过该广告。

Stage 3 要对所有 `ports` 和所有 `dst` 做双重循环，是因为距离向量协议的基本广告对象是“把我当前知道的每个目的地代价告诉每个邻居”。外层端口循环代表每个邻居，内层目的地循环代表本路由器当前转发表中的每个可达主机。Stage 6/7 在这个基础上只改变“某条目的地路由能不能发给某个端口、以及发出去的代价是多少”。

`self.table[dst].port` 是当前路由器到达 `dst` 时实际会使用的下一跳端口。这个端口的来源有两种：直连主机路由由 `add_static_route()` 写入主机所在端口；从邻居广告学来的动态路由由 `handle_route_advertisement()` 写入广告进入的端口，因为要走这条路由就必须先从该端口发给那个邻居。因此在 `send_routes()` 里比较 `self.table[dst].port` 和当前广告端口 `port`，就能判断“这条路由是不是从我现在准备广告的这个邻居方向学来的”。split horizon 遇到相等时不发；poison reverse 遇到相等时发 `INFINITY`。

### Stage 7 实现

`send_routes()` 在 `SPLIT_HORIZON` 未启用且 `POISON_REVERSE` 启用时执行 poison reverse。若表项端口等于当前广告端口，则向该端口发送目的地代价为 `INFINITY` 的广告；否则发送真实表项代价。当前类变量设置为 `SPLIT_HORIZON = False`、`POISON_REVERSE = True`，因此默认运行 poison reverse。

Stage 10 重构后，poison reverse 的判断同样移入 `get_advertised_latency(dst, port)`。如果 `POISON_REVERSE` 为 `True` 且表项端口等于当前广告端口，helper 返回 `INFINITY`；否则进入普通代价截断逻辑。

### Stage 8 实现

`send_routes()` 在每次调用 `send_route()` 时计算要广告的代价：如果表项 `latency < INFINITY`，就广告真实代价；否则广告 `INFINITY`。这个实现只影响发出的路由广告，不改写 `self.table` 中的表项，符合 Stage 8“广告时把超过无穷大的代价截断为 `INFINITY`”的要求。Stage 2 中也已经用 `latency < INFINITY` 限制普通数据包转发，因此不会沿毒化路由转发数据包。

Stage 10 重构后，代价截断由 `get_advertised_latency(dst, port)` 的 `min(self.table[dst].latency, INFINITY)` 完成。`send_routes()` 只负责决定是否发送以及维护历史记录。

### Stage 9 实现

当前类变量设置为 `POISON_EXPIRED = True`。因此 `expire_routes()` 发现过期表项后，会用同一目的地、同一端口、`latency=INFINITY` 的新 `TableEntry` 替换原表项，使后续广告传播毒化路由。

毒化表项的新过期时间使用 `api.current_time() + self.ROUTE_TTL`，符合项目文档要求。这样毒化路由不会立刻消失，而是能在接下来一个 TTL 周期内通过周期性广告继续传播。

当前代码只在 `POISON_EXPIRED` 为 `True` 且原表项 `latency < INFINITY` 时重新写入毒化表项；如果过期表项本身已经是 `INFINITY`，则会进入删除分支，避免永久保留重复毒化项。

### Stage 10 当前状态

Stage 10A 已实现增量触发更新。构造函数中新增 `self.history = {}`，记录最近一次对每个端口、每个目的地发送过的广告代价，结构为 `history[port][dst] = latency`。`send_routes()` 在准备发送某条广告前，先用 `get_advertised_latency(dst, port)` 算出当前应广告的代价；如果 `force=True`，或者该端口从未向该目的地发送过广告，或者本次代价与历史记录不同，才调用 `send_route()`，并同步更新 `self.history[port][dst]`。

Stage 10B 已实现链路事件触发更新。类变量当前设置为 `SEND_ON_LINK_UP = True` 和 `POISON_ON_LINK_DOWN = True`。`handle_link_up()` 添加端口后，若 `SEND_ON_LINK_UP` 为 `True`，调用 `send_routes(force=True, single_port=port)`，只向新端口发送完整路由广告。`handle_link_down()` 删除端口后，先遍历当前转发表找出使用该端口的路由；若 `POISON_ON_LINK_DOWN` 为 `True`，将其中尚未毒化的路由替换为 `latency=INFINITY`、`expire_time=api.current_time()+self.ROUTE_TTL` 的毒化表项；否则直接删除这些表项。只有实际修改过转发表时，才调用一次 `send_routes(force=False)` 发送增量更新。
