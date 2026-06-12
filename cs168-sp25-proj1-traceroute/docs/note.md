# Project 1A Basic Traceroute 笔记

## 项目背景

本项目要求在 `traceroute.py` 中实现一个基础版 traceroute。程序通过 UDP socket 向目标 IP 发送不同 TTL 的探测包，并通过 ICMP socket 接收路由器或目标主机返回的 ICMP 报文。TTL 从 1 开始逐步增大，每一层 TTL 对应“距离本机多少跳”的路由器集合。

`traceroute(sendsock, recvsock, ip)` 的返回值是一个二维列表：第 `i` 个子列表保存 TTL 为 `i+1` 时发现的路由器 IP。每个子列表内部不能重复记录同一个 IP；如果某一跳没有收到任何响应，该子列表可以为空；一旦发现目标 `ip`，应停止后续探测，并且最后一个子列表应为 `[ip]`。函数还需要对每个被探测的 TTL 调用 `util.print_result(routers, ttl)` 输出当前跳的结果。

项目只要求实现 Project 1A。文档中的本地可见测试点包括 IPv4、ICMP、UDP 三类报文头解析，以及基础 traceroute 和多路径 traceroute。

## 各阶段要求汇总

### Stage 1: Run Traceroute Manually

这一阶段不需要提交代码，目的是手动发送 UDP 探测包并观察收到的 ICMP 响应。通过调整 TTL，可以看到中间路由器返回 ICMP Time Exceeded，也可以在 TTL 足够大时看到目标主机返回 ICMP Destination Unreachable / Port Unreachable。该阶段帮助理解真实返回包中包含的外层 IPv4 头、ICMP 头，以及 ICMP payload 中嵌入的原始 IP/UDP 头。

### Stage 2: Parsing Packets

需要补全 `IPv4`、`ICMP`、`UDP` 三个类的构造函数，从原始 bytes 中解析协议头字段，并以主机字节序保存到实例变量中。

`IPv4` 需要解析 version、header length、TOS、total length、identification、flags、fragment offset、TTL、protocol、checksum、source IP 和 destination IP。注意 `header_len` 要保存为字节数，而不是 IPv4 头部中的 4-byte word 数。

`ICMP` 需要解析 type、code 和 checksum。Project 1A 的 traceroute 主要关心 type 11 code 0 的 Time Exceeded，以及 type 3 code 3 的 Destination Unreachable / Port Unreachable。

`UDP` 需要解析 source port、destination port、length 和 checksum。这里 UDP 解析主要用于理解 ICMP payload 中嵌入的原始探测包，基础 traceroute 主逻辑并不依赖 UDP 头字段。

### Stage 3: Basic Traceroute

需要实现 `traceroute()` 主逻辑。程序必须对 TTL `1` 到 `TRACEROUTE_MAX_TTL` 逐层探测，每一层最多发送 `PROBE_ATTEMPT_COUNT` 个 UDP 包。每次发送前用 `sendsock.set_ttl(ttl)` 设置 TTL，再用 `sendsock.sendto(payload, (ip, TRACEROUTE_PORT_NUMBER))` 发出探测包。

收到 ICMP Time Exceeded 时，说明当前 TTL 到达了某个中间路由器，应把外层 IPv4 源地址加入当前 TTL 的路由器集合。当前 TTL 内同一个 IP 只能加入一次。

收到来自目标 `ip` 的 ICMP Port Unreachable 时，说明 UDP 探测包已经到达目标主机。此时应把当前 TTL 的结果设为 `[ip]`，打印这一跳，追加到总结果并立即返回，不再继续探测更大的 TTL。

如果某次探测超时，即 `recvsock.recv_select()` 返回 `False`，则该次探测不产生路由器；如果当前 TTL 的所有探测都没有有效响应，则该 TTL 对应空列表。

## 当前实现过程说明

### 报文头解析实现

`IPv4.__init__()` 先把传入的 `buffer` 转换成完整 bit string，然后按 IPv4 头部字段顺序切片解析。`version` 使用前 4 bit，`header_len` 使用第 4 到第 8 bit 并乘以 4 转换为字节数，`tos`、`length`、`id`、`flags`、`frag_offset`、`ttl`、`proto`、`cksum` 依次从对应 bit 区间解析为整数。源 IP 和目的 IP 分别从 IPv4 头第 12-15 字节、第 16-19 字节解析，并格式化成点分十进制字符串。

当前实现中 `id` 字段按 `bit_string[32:48]` 解析，即完整读取 IPv4 identification 的 16 bit。`flags` 使用第 48-50 bit，`frag_offset` 使用第 51-63 bit，符合 IPv4 头部布局。

`ICMP.__init__()` 同样把输入 bytes 转成 bit string，然后解析前 8 bit 为 `type`，接下来 8 bit 为 `code`，再接下来 16 bit 为 `cksum`。

`UDP.__init__()` 解析前 16 bit 为 `src_port`，接下来 16 bit 为 `dst_port`，再依次解析 16 bit 的 `len` 和 16 bit 的 `cksum`。

### traceroute 主循环实现

`traceroute()` 使用 `"Patato".encode()` 作为 UDP payload。函数初始化 `discoverd_routers` 保存最终返回结果，然后对 `range(1, TRACEROUTE_MAX_TTL + 1)` 中的每个 TTL 做探测。

每进入一个 TTL，先调用 `sendsock.set_ttl(ttl)`，并创建当前跳的 `cur_routers` 列表。随后循环 `PROBE_ATTEMPT_COUNT` 次，每次都向 `(ip, TRACEROUTE_PORT_NUMBER)` 发送一个 UDP 探测包。

发送后先调用 `recvsock.recv_select()`。如果没有可读响应，则跳过当前尝试，继续下一次探测。若有响应，则调用 `recvsock.recvfrom()` 取出原始报文，并先用 `IPv4(buf)` 解析外层 IPv4 头，再从 `buf[ip1.header_len:]` 开始解析 ICMP 头。

当 ICMP 报文为 type 11 code 0 时，当前实现认为这是 TTL 过期导致的 Time Exceeded。它使用外层 IPv4 源地址 `ip1.src` 作为发现到的中间路由器地址；如果该地址还不在 `cur_routers` 中，就加入列表，从而满足“同一 TTL 内不重复记录同一 IP”的要求。

当 ICMP 报文为 type 3 code 3 且外层 IPv4 源地址等于目标 `ip` 时，当前实现认为已经到达目标主机。此时把 `cur_routers` 直接设为 `[ip]`，调用 `util.print_result(cur_routers, ttl)` 输出最终跳，把 `[ip]` 追加到 `discoverd_routers`，然后立即返回。这样即使同一个 TTL 的前几次探测曾收到中间路由器响应，最终结果的最后一层也仍严格满足项目要求中的 `[ip]`。

如果一个 TTL 的所有探测结束后仍未到达目标，函数会把当前 `cur_routers` 追加到 `discoverd_routers`，并调用 `util.print_result(cur_routers, ttl)` 打印这一跳。循环最多执行到 `TRACEROUTE_MAX_TTL`，如果仍未发现目标，则返回已经收集到的所有跳结果。

### 打印与命令行入口

`traceroute()` 本身负责对每个完成的 TTL 调用 `util.print_result()`。文件底部的 `if __name__ == '__main__':` 分支负责命令行运行：它使用 `util.parse_args()` 读取目标主机名，通过 `util.gethostbyname()` 解析为 IP，打印 `traceroute to ...` 开头，然后创建 UDP socket 和 ICMP socket 调用 `traceroute()`。

### 当前完成度判断

当前代码覆盖了 Project 1A 文档中的三个阶段：手动实验代码保留为注释；三个报文头类已经完成字段解析；`traceroute()` 已实现 TTL 逐层探测、每层三次尝试、当前跳去重、超时跳过、发现目标后停止并返回 `[ip]`。

我额外检查并修正了两个会影响完整性的边界：第一，IPv4 `id` 必须读取完整 16 bit；第二，发现目标时最后一层必须只包含 `[ip]`，不能混入同 TTL 下更早收到的中间路由器地址。修正后，本地构造的报文解析检查和目标到达边界检查都能通过。
