# MAX96712 的 PIPE、GMSL 数据映射与 CSI 映射原理

理解 MAX96712，最重要的是先区分三个概念：

1. **GMSL Link：物理链路**，负责从摄像头 Serializer 接收数据。
2. **PIPE：视频数据处理与路由通道**，负责接收、解析、选择和转发视频流。
3. **CSI-2 Output：MIPI CSI-2 输出通道**，负责把处理后的数据发送给 SoC（例如 AGX Orin）。

它们不是一一对应关系。**一个 GMSL Link 不一定只能对应一个 PIPE，一个 PIPE 也不等于一条 CSI Lane。**

下面以 MAX96712 为例，从数据流、PIPE、VC、DT 和 CSI 输出映射几个层次解释。

## 一、先看 MAX96712 内部的数据通路

MAX96712 是四路 GMSL2 解串器。它接收最多四路 Serializer 传来的串行数据，经过内部 PIPE 选择和路由，再通过 MIPI CSI-2 输出给 SoC。

可以先把它理解为：

```text
Camera Sensor
     │
     │ MIPI CSI-2
     │
     ▼
MAX96717 / MAX96717F
     │
     │ GMSL2 串行链路
     │ Link A / B / C / D
     │
     ▼
┌───────────────────────────────────────┐
│              MAX96712                 │
│                                       │
│  GMSL Link A ──┐                      │
│  GMSL Link B ──┼──► PIPE 0 ~ PIPE 7   │
│  GMSL Link C ──┤          │            │
│  GMSL Link D ──┘          ▼            │
│                    VC / DT 映射        │
│                          │            │
│                    CSI Controller     │
│                          │            │
│                    MIPI CSI PHY       │
└──────────────────────────┬────────────┘
                           │
                           │ MIPI CSI-2
                           ▼
                     Jetson NVCSI
                           │
                           ▼
                         VI
                           │
                           ▼
                       Video Node
```

这里有一个非常重要的区别：

- GMSL Link 是物理输入链路。
- PIPE 是 MAX96712 内部的视频数据处理通道。
- CSI Controller 是 CSI-2 数据包组织和输出控制单元。
- CSI PHY 是真正负责 MIPI 电气信号传输的物理接口。

**PIPE 不是 CSI Lane，也不是 CSI Virtual Channel。**

---

## 二、MAX96712 的 PIPE 到底是什么？

### 1. PIPE 是内部视频通道

MAX96712 在 GMSL2 模式下提供 8 个视频 PIPE：

```text
PIPE 0
PIPE 1
PIPE 2
PIPE 3
PIPE 4
PIPE 5
PIPE 6
PIPE 7
```

每个 PIPE 都可以从指定的 GMSL Link 中选择指定的 Stream ID，并将接收到的视频数据送入后续处理和路由逻辑。

可以将 PIPE 理解成一个内部视频数据通道：

```text
GMSL Link
    │
    ▼
Stream ID 选择
    │
    ▼
PIPE
    │
    ▼
VC / DT 映射
    │
    ▼
CSI Controller
```

这里需要注意：

**PIPE 和 GMSL Link 并不是固定的一一对应关系。**

例如：

```text
Link A ──► PIPE 0
Link A ──► PIPE 1
Link A ──► PIPE 2
Link A ──► PIPE 3

Link C ──► PIPE 4
Link C ──► PIPE 5
Link C ──► PIPE 6
Link C ──► PIPE 7
```

这表示同一个 GMSL Link 可以向多个 PIPE 提供不同的 Stream ID。

反过来，多个 GMSL Link 也可以分别映射到不同 PIPE。

### 2. PIPE 选择由 0xF0 ~ 0xF3 控制

这是理解 MAX96712 PIPE 映射最关键的一组寄存器。

| 寄存器 | 配置内容 |
|---|---|
| 0xF0 | PIPE 0、PIPE 1 的 Link 和 Stream ID |
| 0xF1 | PIPE 2、PIPE 3 的 Link 和 Stream ID |
| 0xF2 | PIPE 4、PIPE 5 的 Link 和 Stream ID |
| 0xF3 | PIPE 6、PIPE 7 的 Link 和 Stream ID |
| 0xF4 | PIPE 0~7 的使能 |

每个 PIPE 使用 4 个 bit：

- 2 bit：选择 GMSL Link。
- 2 bit：选择 Serializer Stream ID。

Link 选择：

| Bit 值 | GMSL Link |
|---|---|
| 00 | Link A |
| 01 | Link B |
| 10 | Link C |
| 11 | Link D |

Stream ID 选择：

| Bit 值 | Stream ID | Serializer Pipe |
|---|---|---|
| 00 | 0 | Pipe X |
| 01 | 1 | Pipe Y |
| 10 | 2 | Pipe Z |
| 11 | 3 | Pipe U |

这里的 Stream ID 是 GMSL 视频流选择标识，**不要与 CSI-2 Virtual Channel（VC）混淆**。
**Serializer 端有多个视频输入通道，每个通道通过 Stream ID 标识，MAX96712 根据 Stream ID 选择需要接收的数据流。**

### 3. 举一个寄存器配置例子

假设我们希望：

```text
Link A Stream 0 ──► PIPE 0
Link A Stream 1 ──► PIPE 1

Link C Stream 0 ──► PIPE 4
Link C Stream 1 ──► PIPE 5
```

那么配置如下：

```text
0xF0 = 0x04
0xF2 = 0x48
0xF4 = 0x33
```

解释一下。

**0xF0 = 0x04**

PIPE 0：

```text
Link A = 00
Stream ID = 00
```

PIPE 1：

```text
Link A = 00
Stream ID = 01
```

因此：

```text
PIPE 0 = Link A + Stream 0
PIPE 1 = Link A + Stream 1
```

**0xF2 = 0x48**

PIPE 4：

```text
Link C = 10
Stream ID = 00
```

PIPE 5：

```text
Link C = 10
Stream ID = 01
```

因此：

```text
PIPE 4 = Link C + Stream 0
PIPE 5 = Link C + Stream 1
```

**0xF4 = 0x33**

二进制：

```text
0011 0011
```

表示使能：

```text
PIPE 0
PIPE 1
PIPE 4
PIPE 5
```

这就是 PIPE 选择和使能的基本原理。

相关寄存器定义可以参考 MAX96712 驱动中的 `0xF0 ~ 0xF4` 配置。[GitHub](https://github.com/Seeed-Studio/Linux_for_Tegra/blob/r36.4.3/source/nvidia-oot/drivers/media/i2c/obc_max96712.c?utm_source=chatgpt.com)

---

## 三、GMSL 数据与 PIPE 是如何映射的？

这里需要进一步区分 Serializer 端的 MIPI CSI-2 数据和 GMSL 传输数据。

假设一个摄像头的数据流是：

```text
Camera Sensor
    │
    │ MIPI CSI-2
    │
    ▼
MAX96717
    │
    │ GMSL2
    │
    ▼
MAX96712
```

Sensor 输出的 CSI-2 数据本身包含：

- VC：Virtual Channel。
- DT：Data Type。
- Payload：图像数据。

例如：

```text
VC0 + DT 0x2B + Image Payload
```

其中：

- VC0：虚拟通道 0。
- DT 0x2B：RAW10。
- Payload：图像像素数据。

MAX96717 将输入视频数据通过 GMSL2 发送给 MAX96712。

MAX96712 收到数据后，根据 PIPE Select 配置决定：

```text
哪个 GMSL Link
    +
哪个 Stream ID
    │
    ▼
对应 PIPE
```

注意：

**GMSL Link、Stream ID、CSI VC 是三个不同层次的标识。**
**Stream ID 用来区分 GMSL 传输流，VC ID 用来区分 CSI-2 虚拟通道。**

例如：

```text
Link A
  └── Stream ID 0
         └── PIPE 0
                └── CSI VC 0
                       └── CSI DT 0x2B
```

这四个字段分别表示：

| 字段 | 含义 |
|---|---|
| Link A | MAX96712 的物理 GMSL 输入链路 |
| Stream ID 0 | Serializer 发送的视频流标识 |
| PIPE 0 | MAX96712 内部视频通道 |
| CSI VC 0 | CSI-2 数据包中的虚拟通道编号 |

它们之间需要通过寄存器配置建立对应关系。

## 四、PIPE 与 CSI-2 的映射关系

这是 MAX96712 最容易混淆、也是多摄像头配置最重要的部分。

PIPE 选择完成后，数据还需要经过两个步骤：

1. PIPE 内部的 VC/DT 映射。
2. PIPE 到 CSI Controller 的路由。

### 1. VC / DT 映射

MAX96712 不只是简单地把 GMSL 数据转发到 CSI，还可以修改 CSI-2 数据包的 VC 和 DT。

举个例子：

输入数据：

```text
PIPE 0
  ├── VC0 + DT 0x2B
  ├── VC0 + DT 0x00
  └── VC0 + DT 0x01
```

假设需要将输入的 VC0 映射成 VC2：

```text
输入：
VC0 + DT 0x2B

        │
        ▼
   VC / DT Mapping

        │
        ▼

输出：
VC2 + DT 0x2B
```

注意，这里的映射可以针对 VC 和 DT 组合进行配置，不意味着只能修改 VC。

为什么需要这个功能？

假设有两路摄像头：

```text
Camera 0:
    VC0 + RAW10

Camera 1:
    VC0 + RAW10
```

如果它们需要汇聚到同一个 CSI Controller，那么可以通过 VC 映射区分：

```text
Camera 0:
    PIPE 0
       │
       ▼
    VC0 + RAW10

Camera 1:
    PIPE 1
       │
       ▼
    VC1 + RAW10
```

这样，同一个 CSI Controller 输出的 CSI-2 数据流中就能区分两路摄像头。

这里要注意：**不同摄像头的 VC 不一定必须不同。** 如果它们走不同的 CSI Controller 或不同的独立 CSI 接口，可以使用相同 VC。

### 2. PIPE 到 CSI Controller 的映射

PIPE 选择和 VC/DT 映射完成后，还需要指定数据从哪个 CSI Controller 输出。

可以理解为：

```text
                 MAX96712

PIPE 0 ─────────────┐
                   │
PIPE 1 ─────────────┤
                   ├──► CSI Controller 1
PIPE 2 ─────────────┤
                   │
PIPE 3 ─────────────┘

PIPE 4 ─────────────┐
                   │
PIPE 5 ─────────────┤
                   ├──► CSI Controller 2
PIPE 6 ─────────────┤
                   │
PIPE 7 ─────────────┘
```

上面只是一个示意路由，并非所有模式下的固定默认映射。

MAX96712 可以通过 PIPE-to-Controller 映射配置，将不同 PIPE 的数据送到指定 CSI Controller。

需要特别区分：

- PIPE Select：决定数据从哪个 GMSL Link、哪个 Stream ID 进入 PIPE。
- VC/DT Mapping：决定 CSI-2 数据包的 VC/DT 如何转换。
- Controller Mapping：决定 PIPE 最终输出到哪个 CSI Controller。

这三件事是独立的配置环节。

---

## 五、MAX96712 的 CSI 输出模式

MAX96712 有 4 个 MIPI CSI-2 D-PHY，每个 PHY 可以配置为 2 Lane，也可以组合成 4 Lane 输出。

常见模式如下：

| CSI 模式 | 输出结构 | 物理 Lane 数 |
|---|---|---|
| 4x2 | 4 路 × 2 Lane | 8 Lane |
| 2x4 | 2 路 × 4 Lane | 8 Lane |
| 1x4 | 1 路 × 4 Lane | 4 Lane |
| 1x4A_2x2 | 1 路 × 4 Lane + 2 路 × 2 Lane | 8 Lane |
| 1x4B_2x2 | 1 路 × 4 Lane + 2 路 × 2 Lane | 8 Lane |

这里要注意：

**CSI 输出模式决定物理 PHY/Lane 如何组合，不直接决定有几路摄像头。**

例如，2x4 模式：

```text
             MAX96712

         CSI Controller 1
                 │
          4 Lane CSI
                 │
              Port A
                 │
                 ▼
             Jetson NVCSI


         CSI Controller 2
                 │
          4 Lane CSI
                 │
              Port B
                 │
                 ▼
             Jetson NVCSI
```

在这种模式下，两个 4 Lane CSI 输出可以分别承载多路摄像头的数据。

而 4x2 模式：

```text
             MAX96712

          CSI Controller 0
                 │
              2 Lane
                 │
              Port A

          CSI Controller 1
                 │
              2 Lane
                 │
              Port B

          CSI Controller 2
                 │
              2 Lane
                 │
              Port C

          CSI Controller 3
                 │
              2 Lane
                 │
              Port D
```

具体 PIPE 到 Controller 的默认关系以及可配置范围，需要结合 MAX96712 的 CSI 模式和实际寄存器配置确认，不能直接把某个模式下的 PIPE 分组套用到另一个模式。

---

## 六、结合四路 GMSL 摄像头理解完整映射

假设 MAX96712 接入四个摄像头：

```text
Camera 0 ── Serializer 0 ── Link A
Camera 1 ── Serializer 1 ── Link B
Camera 2 ── Serializer 2 ── Link C
Camera 3 ── Serializer 3 ── Link D
```

每个摄像头只发送一个 Stream ID 0。

可以配置成：

| 摄像头 | GMSL Link | Stream ID | MAX96712 PIPE |
|---|---|---|---|
| Camera 0 | A | 0 | PIPE 0 |
| Camera 1 | B | 0 | PIPE 1 |
| Camera 2 | C | 0 | PIPE 4 |
| Camera 3 | D | 0 | PIPE 5 |

对应 PIPE 选择寄存器：

```text
0xF0 = 0x04    // PIPE 0: A/Stream0, PIPE 1: B/Stream0
0xF2 = 0x8C    // PIPE 4: C/Stream0, PIPE 5: D/Stream0
0xF4 = 0x33    // Enable PIPE 0、1、4、5
```

这里的 `0xF0 = 0x04` 和 `0xF2 = 0x8C` 是根据前面介绍的寄存器位定义计算的配置值。

假设采用 2x4 输出模式，可以进一步将：

```text
PIPE 0、PIPE 1 ──► CSI Controller 1
PIPE 4、PIPE 5 ──► CSI Controller 2
```

再通过 VC 映射：

```text
Camera 0 ──► VC0
Camera 1 ──► VC1
Camera 2 ──► VC0
Camera 3 ──► VC1
```

最终：

```text
CSI Port A:
    VC0 ── Camera 0
    VC1 ── Camera 1

CSI Port B:
    VC0 ── Camera 2
    VC1 ── Camera 3
```

这里有一个重要结论：

**同一个 CSI Port 可以同时承载多个 VC；同一个 VC 也可以在不同 CSI Port 上重复使用。**

这就是通过 GMSL Link、PIPE、VC 和 CSI Controller 实现多摄像头汇聚的基本原理。

---

## 七、Jetson AGX Orin 中的 CSI 映射

上面讲的是 MAX96712 内部映射，接下来还要考虑 Jetson 端。

在 Jetson 上，数据通路是：

```text
MAX96712
    │
    │ CSI-2
    ▼
Jetson NVCSI
    │
    │ CSI Channel
    ▼
Jetson VI
    │
    ▼
/dev/videoX
```

设备树中通常需要描述两侧的连接关系。

MAX96712 侧：

```dts
max96712_out0: endpoint {
    port-index = <0>;
    bus-width = <4>;
    remote-endpoint = <&csi_in0>;
};
```

Jetson NVCSI 侧：

```dts
csi_in0: endpoint {
    port-index = <0>;
    bus-width = <4>;
    remote-endpoint = <&max96712_out0>;
};
```

具体属性取决于 NVIDIA 当前驱动和设备树绑定，以上只是结构示意。

这里尤其要注意：

| 配置项 | 含义 |
|---|---|
| MAX96712 PIPE | 解串器内部数据通道 |
| MAX96712 CSI Controller | 解串器内部 CSI 输出控制器 |
| `port-index` | Jetson 侧 CSI/NVCSI 端口索引 |
| `bus-width` | CSI 数据 Lane 数 |
| `vc-id` | 摄像头对应的 CSI Virtual Channel |
| `data-lanes` | MIPI 物理 Lane 映射 |

**`port-index` 不是 MAX96712 的 PIPE 编号。**

它们分别属于解串器内部和 Jetson SoC 两个不同的硬件层次。

Linux 设备树中，MAX96712 的 GMSL 输入端口通常使用 `port@0` ~ `port@3`，CSI 输出端口使用 `port@4`。这也能从 Linux 的 MAX96712 Device Tree Binding 中看到。[GitHub](https://github.com/NVIDIA-BaseOS-6/linux-nvidia-6.5/blob/main/Documentation/devicetree/bindings/media/i2c/maxim%2Cmax96712.yaml?utm_source=chatgpt.com)

---

## 八、结合你之前的 8 路摄像头配置

你之前讨论过的配置是：

```text
gs0 ~ gs3:
    PIPE 0 ~ PIPE 3
    VC0
    port-index 0 ~ 3

gs4:
    PIPE 4
    VC0
    port-index 4

gs5:
    PIPE 4
    VC2
    port-index 4

gs6:
    PIPE 6
    VC0
    port-index 6

gs7:
    PIPE 6
    VC2
    port-index 6
```

这里有一个值得重点理解的地方：

### 为什么 gs4 和 gs5 可以共用 PIPE 4？

因为一个 PIPE 不一定只能传输一个 VC。

如果同一个 GMSL Link 上有多个 VC 数据流，PIPE 可以承载这些数据流，再通过 CSI 输出映射进行处理。

例如：

```text
Link C
   │
   ├── VC0 ──┐
   │         │
   └── VC2 ──┤
             ▼
           PIPE 4
             │
             ▼
        CSI Controller
             │
             ▼
          CSI Port
```

因此：

```text
gs4: PIPE 4 + VC0
gs5: PIPE 4 + VC2
```

在逻辑上是成立的。

但必须确认 Serializer 确实将两个 VC 放在同一个 GMSL Stream ID 中，并且 MAX96712 的 PIPE 配置选择了这个 Stream ID。

另外，**PIPE 4 和 PIPE 6 是否能够分别承载你期望的 VC 数据，还需要结合实际 CSI Controller 路由、VC/DT 映射以及 CSI 输出模式验证。**

不能仅凭设备树中 `vc-id` 不同，就认为 MAX96712 已经完成了相应的数据映射。

---

## 九、总结：记住这四层映射

| 层次 | 解决的问题 | 典型配置 |
|---|---|---|
| GMSL Link → PIPE | 哪一路 GMSL 数据进入哪个 PIPE | 0xF0~0xF3 |
| PIPE Enable | 哪些 PIPE 工作 | 0xF4 |
| PIPE → CSI Controller | PIPE 从哪个 CSI Controller 输出 | PIPE-to-Controller Mapping |
| CSI VC/DT → SoC | 数据包如何被 SoC 区分和接收 | VC/DT Mapping、NVCSI/VI DT |

可以把整个映射关系记成：

```text
GMSL Link + Stream ID
          │
          ▼
        PIPE
          │
          ▼
      VC / DT Mapping
          │
          ▼
    CSI Controller
          │
          ▼
       CSI PHY
          │
          ▼
     Jetson NVCSI
          │
          ▼
        Jetson VI
```

### MAX96717FR 的 PIPE Z 可以承载多个 VC
这点在 ADI 的 MAX96717FR User Guide 里有明确说明：
- MAX96717FR 只有一个 CSI-2 输入端口和一个视频 PIPE：Pipe Z。
- CSI-2 数据包本身带有 VC 和 DT 信息。
- Pipe Z 可以接收多个 VC，例如 VC0、VC1、VC2。
- VC_SELZ_L（寄存器 0x030D）控制是否允许 VC0～VC7；`VC_SELZ_H`（0x030E）控制 VC8～VC15。
- 默认值为 0xFF，表示对应范围内的 VC 都允许通过。
- 数据经过 Pipe Z 后，再由 TX_STR_SEL（0x005B[1:0]）分配 GMSL Stream ID。Analog Devices
所以，对 MAX96717FR 来说，可以这样理解：
MAX96717FR CSI 输入
    │
    ├── CSI-2 VC0：左目图像
    ├── CSI-2 VC1：右目图像
    └── CSI-2 VC2：其他数据
            │
            ▼
        Pipe Z
            │
            │  TX_STR_SEL = 2
            ▼
       GMSL Stream ID 2

这里的 Pipe Z 是一条视频数据通路，不是只能容纳一个 VC 的 FIFO，也不是只能传一个摄像头的数据。它可以承载多个 VC 的 CSI-2 数据包，前提是输入数据格式、过滤配置和链路带宽满足要求。

### 双目摄像头有两种典型连接方式
两个摄像头的数据先合并，再进入一个 Serializer
例如，两个摄像头先经过一个 CSI-2 Aggregator，将两路图像合并成不同 VC：
左目 Camera ── VC0 ──┐ ── VC1 ──右目 Camera 
                     │
                     ▼
               CSI-2 Aggregator
                     │
                     │ CSI-2：VC0 + VC1
                     ▼
                MAX96717FR
                     │
                   Pipe Z
                     │
              Stream ID = 2
                     │
                  GMSL
                     │
                     ▼
                 MAX96712
                     │
              对应的输入 PIPE
                     │
                 CSI-2 输出
                     │
              ┌──────┴──────┐
              ▼             ▼
           VC0 左目       VC1 右目
           
## 串行器的 情况描述
MAX96717 系列的 VC 支持情况
ADI 的 MAX96717/F/R User Guide 第 3 页给出了明确的型号差异：
| Serializer 型号 | CSI-2 输入端口 | MIPI D-PHY Lane | 内部视频 PIPE | VC 支持数量 | VC 范围 |
|---|---:|---:|---|---:|---|
| MAX96717 | 1 | 4 | Pipe Z（1 条） | 16 | VC0～VC15 |
| MAX96717F | 1 | 4 | Pipe Z（1 条） | 16 | VC0～VC15 |
| MAX96717R | 1 | 4 | Pipe Z（1 条） | 4 | VC0～VC3 |
这三个型号都不是同时具有 X/Y/Z/U 四个独立视频 PIPE，而是支持PIPE Z。

| 型号 | 芯片类型 | 视频输入/接收接口 | 内部视频 PIPE | VC 支持数量 | VC 范围 |
|---|---|---|---|---:|---|
| MAX96705 | Serializer（GMSL1） | 并行视频输入 | 传统单路视频通路，非 X/Y/Z/U 架构 | 不适用 | 无 CSI-2 VC |
| MAX9295A | Serializer（GMSL2） | 2 个 CSI-2 输入端口（A/B） | 4 条：X/Y/Z/U | 4 | VC0～VC3 |
| MAX96717 | Serializer（GMSL2） | 1 个 CSI-2 输入端口 | 1 条：Z | 16 | VC0～VC15 |
| MAX96717F | Serializer（GMSL2） | 1 个 CSI-2 输入端口 | 1 条：Z | 16 | VC0～VC15 |
| MAX96717R | Serializer（GMSL2） | 1 个 CSI-2 输入端口 | 1 条：Z | 4 | VC0～VC3 |
| MAX9295D | Serializer（GMSL2） | 2 个 CSI-2 输入端口 | 4 条：X/Y/Z/U | 4 | VC0～VC3 |

对于 MAX9295D，需要区分两个概念：
1. **内部 PIPE 数量：**共有 4 条，分别是 X、Y、Z、U。
2. **VC 支持能力：**芯片支持 4 个 CSI-2 Virtual Channel（VC0～VC3），这是 ADI 产品规格中标注的 4-Channel CSI-2 VC Support。

### Gemini-335Lg 实际输出哪些数据？
| 数据流 | 含义 | 相机侧源 VC | Serializer Stream ID | Serializer PIPE |
|---|---|---:|---:|---|
| Depth | 深度图 | VC0 | 0 | X |
| RGB | 彩色图 | VC1 | 1 | Y |
| IR_L | 左红外图 | VC2 | 2 | Z |
| IR_R | 右红外图 | VC3 | 3 | U |
所以，Gemini-335Lg 是一个非常好的例子：四条 Serializer PIPE 分别承载 Depth、RGB、左 IR、右 IR，而不是一条 PIPE 承载四个 VC。

这个绑定关系有驱动决定的。

Gemini-335Lg 并不是只有一个图像 Sensor，而是有左右两个 IR Sensor，另外还有一个 RGB Sensor。它们集成在同一个相机模组中，通过一条 GMSL2 链路向 Jetson 传输数据。
奥比中光官方数据手册的系统框图明确标出了 Left IR、Right IR、RGB、ISP 和 MX6800。Orbbec
1. 为什么叫双目？
**因为它有两个物理位置不同的红外成像模块：**
- Left IR：左目红外 Sensor。
- Right IR：右目红外 Sensor。
两个 Sensor 同时观察同一个场景，由于安装位置存在约 95 mm 的基线距离，因此左右图像存在视差。

## analog 官网
https://www.analog.com/en/search.html?query=MAX96717
