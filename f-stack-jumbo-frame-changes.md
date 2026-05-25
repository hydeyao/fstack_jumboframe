# F-Stack 启用巨型帧（Jumbo Frame）改动说明

## 适用环境

| 项目 | 选择 |
|------|------|
| F-Stack 分支 | `dev` / `master`（最新版） |
| DPDK 版本 | 22.11 / 23.x（新 API，使用 `rxmode.mtu`） |
| MTU 配置方式 | 从 `config.ini` 动态读取 |
| mbuf 方案 | 单段大 mbuf（不启用 scatter/gather） |

## 改动范围

共涉及 **5 个文件**：

1. `config.ini` —— 新增 2 个配置项
2. `lib/ff_config.h` —— 在配置结构体中加 2 个字段
3. `lib/ff_config.c` —— 解析新的配置项
4. `lib/ff_dpdk_if.c` —— 核心改动（3 处）
5. `lib/ff_veth.c` —— 同步 FreeBSD 协议栈的 ifnet MTU

---

## 改动 1：`config.ini`

**位置**：搜索 `pkt_tx_delay=100`，在其下方添加新配置。

**新增内容**：

```ini
# Jumbo frame MTU. Default 0 means disabled (use standard ETHERMTU=1500).
# Typical jumbo values: 9000, 9216.
# Must be <= dev_info.max_mtu of the NIC, and all switches / peers
# on the L2 path must be configured for the same MTU.
jumbo_mtu=0

# Per-mbuf data room size (bytes), including RTE_PKTMBUF_HEADROOM (128).
# 0 = use RTE_MBUF_DEFAULT_BUF_SIZE (2176, sufficient for standard 1500 MTU).
# For single-segment jumbo, set to (jumbo_mtu + ~256) rounded up to 64,
# e.g. jumbo_mtu=9000 -> mbuf_size=9472 ;
#      jumbo_mtu=9216 -> mbuf_size=9728.
# Leave at 0 to let the code auto-compute it from jumbo_mtu.
mbuf_size=0
```

---

## 改动 2：`lib/ff_config.h`

**位置**：在 `struct ff_dpdk_cfg` 中，找到 `int vlan_strip;`（或类似的 `vlan_strip` 字段）。

**在该字段下方添加**：

```c
    /* Jumbo frame support. 0 = disabled (use ETHERMTU=1500). */
    uint16_t jumbo_mtu;

    /* Per-mbuf data room size. 0 = RTE_MBUF_DEFAULT_BUF_SIZE. */
    uint32_t mbuf_size;
```

---

## 改动 3：`lib/ff_config.c`

**位置**：在 `dpdk_cfg_handler()` 函数中，搜索：

```c
} else if (strcmp(name, "vlan_strip") == 0) {
    cfg->dpdk.vlan_strip = atoi(value);
    return 1;
```

**在这段 `else if` 块之后添加**：

```c
    } else if (strcmp(name, "jumbo_mtu") == 0) {
        cfg->dpdk.jumbo_mtu = (uint16_t)atoi(value);
        return 1;
    } else if (strcmp(name, "mbuf_size") == 0) {
        cfg->dpdk.mbuf_size = (uint32_t)atoi(value);
        return 1;
```

---

## 改动 4：`lib/ff_dpdk_if.c`（共 4 处子改动）

### 4a. 添加宏定义

**位置**：搜索 `#define BITS_PER_HEX`。

**在其下方添加**：

```c
/* Ethernet overhead: dst+src MAC + ethertype + CRC. VLAN handled separately. */
#define FF_ETHER_OVERHEAD (RTE_ETHER_HDR_LEN + RTE_ETHER_CRC_LEN)
```

### 4b. 修改 mbuf pool 创建逻辑

**位置**：在 `init_mem_pool()` 函数中，搜索：

```c
rte_pktmbuf_pool_create(s, nb_mbuf,
    MEMPOOL_CACHE_SIZE, 0, RTE_MBUF_DEFAULT_BUF_SIZE, socketid);
```

**替换为**：

```c
        /*
         * Choose mbuf data room.
         * If user explicitly set mbuf_size, use it; otherwise if jumbo is
         * enabled, auto-size to (jumbo_mtu + overhead + headroom) rounded
         * up to 64; otherwise fall back to RTE_MBUF_DEFAULT_BUF_SIZE.
         */
        uint16_t mbuf_data_size = RTE_MBUF_DEFAULT_BUF_SIZE;
        if (ff_global_cfg.dpdk.mbuf_size > 0) {
            mbuf_data_size = (uint16_t)ff_global_cfg.dpdk.mbuf_size;
        } else if (ff_global_cfg.dpdk.jumbo_mtu > 0) {
            uint32_t need = ff_global_cfg.dpdk.jumbo_mtu + FF_ETHER_OVERHEAD
                            + RTE_PKTMBUF_HEADROOM;
            mbuf_data_size = (uint16_t)RTE_ALIGN_CEIL(need, 64);
        }
        printf("mbuf pool socket %d, data room=%u\n",
            socketid, mbuf_data_size);

        pktmbuf_pool[socketid] =
            rte_pktmbuf_pool_create(s, nb_mbuf,
                MEMPOOL_CACHE_SIZE, 0, mbuf_data_size, socketid);
```

### 4c. 在 `init_port_start` 中设置 MTU

**位置**：搜索：

```c
port_conf.rxmode.offloads &= ~RTE_ETH_RX_OFFLOAD_KEEP_CRC;
```

**在该行下方添加**：

```c
                /*
                 * Jumbo frame support.
                 * DPDK 22.11+: set rxmode.mtu (L3 MTU). PMDs compute
                 * max frame length internally. The explicit
                 * rte_eth_dev_set_mtu() call below is a safety net.
                 */
                if (ff_global_cfg.dpdk.jumbo_mtu > 0) {
                    uint16_t want_mtu = ff_global_cfg.dpdk.jumbo_mtu;

                    if (dev_info.max_mtu && want_mtu > dev_info.max_mtu) {
                        rte_exit(EXIT_FAILURE,
                            "port %u: requested jumbo_mtu %u > NIC max_mtu %u\n",
                            port_id, want_mtu, dev_info.max_mtu);
                    }
                    if (dev_info.min_mtu && want_mtu < dev_info.min_mtu) {
                        rte_exit(EXIT_FAILURE,
                            "port %u: requested jumbo_mtu %u < NIC min_mtu %u\n",
                            port_id, want_mtu, dev_info.min_mtu);
                    }

                    port_conf.rxmode.mtu = want_mtu;
                    /* Keep LRO size consistent if LRO ever gets enabled. */
                    port_conf.rxmode.max_lro_pkt_size = want_mtu;
                    printf("port %u: jumbo enabled, MTU=%u\n",
                        port_id, want_mtu);
                }
```

> **注意**：如果你的 DPDK 版本不支持 `max_lro_pkt_size` 字段，编译会报错，
> 把那一行注释掉即可（不影响功能）。

### 4d. 在 `rte_eth_dev_start` 之前再调一次 `set_mtu`

**位置**：搜索：

```c
ret = rte_eth_dev_start(port_id);
```

**在该行上方添加**：

```c
            /*
             * Some PMDs (or in some queue-setup orderings) ignore rxmode.mtu
             * passed at configure() time, so set MTU explicitly here too.
             * Must be called BEFORE rte_eth_dev_start().
             */
            if (ff_global_cfg.dpdk.jumbo_mtu > 0) {
                ret = rte_eth_dev_set_mtu(port_id, ff_global_cfg.dpdk.jumbo_mtu);
                if (ret < 0) {
                    printf("WARNING: rte_eth_dev_set_mtu(port=%u, mtu=%u) failed: %s\n",
                        port_id, ff_global_cfg.dpdk.jumbo_mtu,
                        rte_strerror(-ret));
                }
            }
```

---

## 改动 5：`lib/ff_veth.c`

**前置检查**：确认文件顶部已 `#include "ff_config.h"`。
若未包含，请在文件顶部 `#include` 区域添加：

```c
#include "ff_config.h"
```

**位置**：搜索：

```c
ifp->if_mtu = ETHERMTU;
```

**替换为**：

```c
    if (ff_global_cfg.dpdk.jumbo_mtu > 0) {
        ifp->if_mtu = ff_global_cfg.dpdk.jumbo_mtu;
    } else {
        ifp->if_mtu = ETHERMTU;
    }
```

---

## 编译与验证

### 1. 编译

```bash
cd ~/yh_work/f-stack/lib
make clean && make 2>&1 | tee build.log

# 检查报错
grep -E "error:" build.log | head
```

**常见编译错误及处理**：

| 报错 | 处理方法 |
|------|---------|
| `'ff_global_cfg' undeclared` | 在出错的文件顶部加 `#include "ff_config.h"` |
| `'max_lro_pkt_size' has no member` | 注释掉改动 4c 中的 `port_conf.rxmode.max_lro_pkt_size = want_mtu;` |
| `'RTE_ALIGN_CEIL' undeclared` | 添加 `#include <rte_common.h>`，通常已包含 |

### 2. 配置示例

`config.ini` 启用 MTU 9000：

```ini
[dpdk]
lcore_mask=1
channel=4
promiscuous=1
numa_on=1
tso=0                # 第一次跑务必关掉，跑通了再考虑开
vlan_strip=1
jumbo_mtu=9000
mbuf_size=0          # 让代码自动计算（9000 -> 9152）
```

### 3. 运行时验证

```bash
# 启动 F-Stack 应用后查看日志，应看到：
#   create mbuf pool on socket 0, mbuf data room=9152
#   port 0: jumbo enabled, MTU=9000

# 查接口 MTU
./tools/ifconfig/ifconfig f-stack-0
# 应看到: mtu 9000

# 在普通 Linux 端测试（不分片大包 ping）
ping -M do -s 8972 <fstack-ip>
# 8972 = 9000 - 20 (IP hdr) - 8 (ICMP hdr)
# 应能正常收到 reply
```

---

## 关键设计决策

### 为什么用 `rxmode.mtu` 而不是 `max_rx_pkt_len`？

DPDK 22.11 已删除 `max_rx_pkt_len` 字段，新 API 直接用 L3 MTU 表示，
PMD 内部自行加上 L2 头和 CRC 计算最大帧长。同时 `DEV_RX_OFFLOAD_JUMBO_FRAME`
这个 offload flag 也废弃了 —— 只要 MTU > 1500，PMD 自动按 jumbo 处理。

### 为什么不开 `RTE_ETH_RX_OFFLOAD_SCATTER`？

按"单段 mbuf"方案。只要 `mbuf_data_size >= max_pkt_len + headroom`，
PMD 就能把整个 jumbo 帧塞进一个 mbuf 段，无需启用 scatter。

- **优点**：TCP 栈完全不用处理链式 mbuf，性能和稳定性更好。
- **代价**：mbuf pool 内存占用约 4 倍膨胀（2176 → 9472 字节/mbuf）。

### `mbuf_size` 自动计算公式

```text
need = jumbo_mtu + 14 (eth hdr) + 4 (CRC) + 128 (headroom)
     = 9000 + 14 + 4 + 128 = 9146
mbuf_data_size = align_up(9146, 64) = 9152
```

如果使用 VLAN 双标签或 QinQ，建议手动设 `mbuf_size` 留出额外 8 字节余量。

### `rte_eth_dev_set_mtu` 的位置

必须在 `rte_eth_dev_configure()` 之后、`rte_eth_dev_start()` 之前调用。
patch 中放在 RX/TX queue setup 完成后、`dev_start` 之前，符合
ixgbe、i40e、mlx5、virtio 等主流 PMD 的要求。

### 多进程一致性

`jumbo_mtu` 和 `mbuf_size` 在 **primary 和所有 secondary 进程的
`config.ini` 中必须完全一致**，否则 secondary 进程 lookup mempool 时
会成功但 buf_len 假设错误，导致运行时崩溃。

---

## 限制与待办事项

### 本次未涵盖的内容

- **KNI**：若启用了 KNI，还需修改 `lib/ff_dpdk_kni.c` 中的 `kni_change_mtu`
  回调（默认实现通常已放行 jumbo MTU，但建议检查），并在内核侧
  `ip link set kni0 mtu 9000`。
- **TSO 互动**：开启 jumbo 后 TSO 的分片单位变化，建议先保持 `tso=0`
  跑通基础流程，再单独验证 TSO + jumbo 的组合。
- **PMD 兼容性**：不同网卡支持的最大 MTU 不同：
  - ixgbe: ~15.5 KB
  - i40e: ~9.7 KB
  - mlx5: 取决于固件配置
  - virtio: 需 host 端开启 `mrg_rxbuf`
  patch 中已加上 `dev_info.max_mtu` 检查，能避免对不支持的 PMD 误配。

### 适用场景提醒

- 高并发短连接（HTTP 反代等）：开 jumbo 收益很小，TCP MSS 仍受客户端协商限制。
- jumbo 真正受益的场景：**同 LAN 大块吞吐**（存储、内部 RPC、视频流）。
- 如果目标是单流吞吐更高，先考虑开启 **TSO/LRO**，收益通常比 jumbo 更直接。

---

## 回滚

直接把 `config.ini` 中的 `jumbo_mtu=0`（或删掉该行）即可关闭。
代码改动完全向后兼容 —— `jumbo_mtu=0` 时行为与改动前完全一致。
