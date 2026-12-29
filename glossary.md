# IC 设计词表

本词表共 593 条，以 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 发布：须署名，不得用于商业目的，改编后须以相同许可分享。

- **改编的 218 条**：来自 [《IC 設計概論 / Introduction to IC Design》](https://github.com/chenwei810/IC_Design_Introduction)（Copyright (c) 2026 the authors and contributors，CC BY-NC-SA 4.0）的[附錄 A 術語總表](https://github.com/chenwei810/IC_Design_Introduction/blob/d621781e2d5908afdb541466edb5685c2eb0834e/zh-TW/appendix/glossary.md)和[附錄 B 設計現場行話](https://github.com/chenwei810/IC_Design_Introduction/blob/d621781e2d5908afdb541466edb5685c2eb0834e/zh-TW/appendix/jargon.md)。所做修改：合并两个附录；转换为简体中文和大陆常用术语；调整部分说明的措辞；补充少量别称；删去章节栏和例句。
- **自行撰写的 375 条**：说明为独立撰写，译名采用大陆通行说法。其中 46 条是本项目自行补充的常用词，其余选词时参考了以下来源的术语名称：
  - 开放许可的项目文档：[oh](https://github.com/aolofsson/oh/blob/7edfcb5f0506fb854449fbe09598a7ec88bb2067/docs/chip_glossary.md)（MIT）、[SiliconCompiler](https://github.com/siliconcompiler/siliconcompiler/blob/3794279ae18f56b448dad8212430ea2dfa56bdd8/docs/user_guide/glossary.rst)（Apache-2.0）、[SkyWater PDK](https://github.com/google/skywater-pdk/blob/7198cf647113f56041e02abf3eb623692820c5e1/docs/glossary.rst)（Apache-2.0）、[OpenTitan](https://github.com/lowRISC/opentitan/blob/6e706f4e828c8c701a50da8aa7e0d36c07e33929/doc/glossary.md)（Apache-2.0）、[LibreLane](https://github.com/librelane/librelane/blob/cacba4a2c0b0c5a4319753752f88ea6276c0a79f/docs/source/glossary.md)（Apache-2.0）、[cocotb](https://github.com/cocotb/cocotb/blob/38fcee94c8a9034f4b6276ad0401ae286d20d7e8/docs/source/glossary.rst)（BSD-3-Clause）和 [RISC-V Glossary](https://github.com/riscv/riscv-glossary/tree/507d38aef866b74927e0b871373f95cde99c6fa9)（CC BY 4.0）。
  - 政府开放数据：國家教育研究院 [2015] [[電子工程學術名詞](https://data.gov.tw/dataset/15415)]。此開放資料依政府資料開放授權條款 (Open Government Data License) 進行公眾釋出，使用者於遵守本條款各項規定之前提下，得利用之。政府資料開放授權條款：https://data.gov.tw/license
  - 仅参考术语名称、未使用其释义：[jun1okamura 的用語集](https://github.com/jun1okamura/glossary_semiconductor_design_terms_for_beginners)、[PTI](https://www.pti-inc.com/glossary/topics/ic-design-eda/) 和 [Avnet ASIC](https://www.avnet-asic.com/glossary/)。

“缩写/别称”一栏中，“（行话）”表示口头说法，“—”表示没有。

| 英文 | 中文 | 缩写/别称 | 说明 |
|---|---|---|---|
| 3D Integrated Circuit | 三维集成电路 | 3D IC | 把多颗裸片或多层器件垂直堆叠，并在上下层之间直接互连的芯片 |
| 8b/10b Encoding | 8b/10b 编码 | — | 把 8 位数据编成 10 位传输，使 0 和 1 的数量接近平衡，并保证有足够的跳变供接收端恢复时钟 |
| Accumulator | 累加器 | — | 不断把新的乘积加进总和，并记住总和的寄存器 |
| Activation | 激活值 | — | 神经网络每一层的输入数据 |
| Adder | 加法器 | — | 把两个二进制数相加的组合逻辑 |
| Advanced eXtensible Interface | AXI 总线 | AXI | AMBA 中面向高性能的总线协议，读写通道彼此独立，支持突发传输和乱序完成 |
| Advanced High-performance Bus | AHB 总线 | AHB | AMBA 中的流水线式总线，常用来连接处理器、存储器与 DMA |
| Advanced Microcontroller Bus Architecture | AMBA 总线标准 | AMBA | Arm 制定的片上互连标准系列，包括 APB、AHB 和 AXI |
| Advanced Node | 先进工艺节点 | — | 处于业界前沿的工艺世代，密度高、速度快，但掩模与设计成本也高 |
| Advanced Peripheral Bus | APB 总线 | APB | AMBA 中结构最简单的总线，用来访问 UART、定时器等低速外设的寄存器 |
| Always-On Domain | 常开电源域 | AON | 芯片休眠时仍然供电的区域，负责唤醒和电源管理 |
| Analog and Mixed-Signal | 模拟与混合信号 | AMS | 模拟电路，以及同时包含模拟与数字电路的设计类型 |
| Analog Circuit | 模拟电路 | — | 处理连续变化的电压或电流的电路 |
| Analog Front End | 模拟前端 | AFE | 位于传感器或天线与数字电路之间，负责放大、滤波和转换信号的电路 |
| Analog-to-Digital Converter | 模数转换器 | ADC | 把连续变化的电压转换成数字值的电路 |
| Annealing | 退火 | — | 加热晶圆，以修复晶格损伤并激活掺杂原子的工艺 |
| Antenna Diode | 天线二极管 | — | 接在栅极附近的导线上、把制造时积累的电荷泄放到衬底的二极管，用来修复天线违例 |
| Antenna Effect | 天线效应 | — | 制造时长金属线收集电荷，损伤所连接的栅极 |
| Application Binary Interface | 应用程序二进制接口 | ABI | 规定编译后的程序如何传递参数、使用寄存器和调用系统服务的约定 |
| Application-Specific Integrated Circuit | 专用集成电路 | ASIC | 为特定用途设计和制造的芯片 |
| Arbiter | 仲裁器 | — | 多个请求者争用同一资源时，决定先后顺序的电路 |
| Architecture Model | 架构模型 | — | 写 RTL 之前，用软件模拟数据流与性能的模型 |
| Arithmetic Logic Unit | 算术逻辑单元 | ALU | 处理器里执行加减、比较和逻辑运算的电路 |
| Arrival Time | 到达时间 | — | 信号沿路径实际到达某一点的时刻 |
| ASIC Design Flow | ASIC 设计流程 | — | 从规格、RTL、验证、综合到物理设计与流片的整套步骤 |
| Assertion | 断言 | — | 写在设计或测试平台里、永远必须成立的规则 |
| Asynchronous FIFO | 异步 FIFO | — | 在两个时钟域之间安全传递大量数据的队列 |
| Asynchronous Logic | 异步逻辑 | 异步电路 | 不靠统一的时钟、用握手信号协调先后的电路 |
| Asynchronous Reset | 异步复位 | — | 不必等时钟就立刻生效的复位 |
| At-speed Test | 全速测试 | — | 用正常工作频率捕获结果，找出延迟类缺陷的测试 |
| Atomic Layer Deposition | 原子层沉积 | ALD | 每个循环只沉积原子级厚度薄膜的工艺，厚度控制非常精确 |
| Automatic Test Equipment | 自动测试设备 | ATE；测试机 | 量产时向芯片施加测试向量，并判断是否合格的设备 |
| Automatic Test Pattern Generation | 自动测试向量生成 | ATPG | 用工具算出能找出制造缺陷的测试数据 |
| Back End of Line | 后道工艺 | BEOL | 晶体管完成之后，制作多层金属互连的工艺阶段 |
| Back to the Front End | 退回前端 | — | 问题大到要回头改 RTL |
| Ball Grid Array | 球栅阵列封装 | BGA | 用底部阵列排列的焊球作为引脚的封装，可以容纳大量引脚 |
| Bandgap Reference | 带隙基准 | BGR | 输出几乎不随温度和电源电压变化的基准电压的电路 |
| Bandwidth | 带宽 | — | 单位时间内能传输的数据量；在模拟电路里指能正常处理的频率范围 |
| Barrel Shifter | 桶形移位器 | — | 用多级多路选择器一次移动任意位数的组合电路 |
| Baud Rate | 波特率 | — | 每秒传输的符号数；在 UART 里等于每秒传输的位数 |
| Behavioral Model | 行为级模型 | — | 只描述功能和外部表现、不描述具体电路结构的模型 |
| BiCMOS | BiCMOS 工艺 | — | 在同一颗芯片上同时制作双极型晶体管与 CMOS 的工艺 |
| Bipolar Junction Transistor | 双极型晶体管 | BJT | 用基极电流控制集电极电流的晶体管，常用于带隙基准等模拟电路 |
| Bit Error Rate | 误码率 | BER | 接收到的错误位数占总位数的比例，用来衡量链路质量 |
| Bit Line | 位线 | bitline | 存储阵列里同一列单元共用的数据线 |
| Bitstream | 比特流 | 位流 | 用来配置 FPGA 内部逻辑与连线的二进制文件 |
| Black Box | 黑盒 | blackbox | 只知道接口、看不到内部内容的模块，工具不处理它的内部 |
| Blocking Assignment | 阻塞赋值 | — | Verilog 的 `=`，同一个块的下一行马上看到新值 |
| Body Effect | 体效应 | — | 源极与衬底之间的电压改变晶体管阈值电压的现象 |
| Bond Pad | 焊盘 | Pad | 芯片上与封装连接的金属触点 |
| Boolean Algebra | 布尔代数 | — | 只用真和假两种取值做运算的代数，是化简组合逻辑的基础 |
| Booth Algorithm | 布斯算法 | Booth 编码 | 对乘数重新编码、减少部分积数量的乘法方法 |
| Boundary Scan | 边界扫描 | — | 在每个 I/O 旁加入扫描单元，通过 JTAG 检查电路板连线的方法 |
| Bring-up | 点亮 | — | 芯片第一次回来时，依次通电并确认基本功能 |
| Buffer | 缓冲器 | — | 增强信号驱动能力或增加延迟的单元 |
| Built-In Self-Repair | 内建自修复 | BISR | 芯片根据自测试结果，自动用冗余单元替换坏掉的存储单元 |
| Built-In Self-Test | 内建自测试 | BIST | 在芯片内产生测试激励并检查结果，减少对外部测试机的依赖 |
| Bumping | 凸点制作 | — | 在晶圆的焊盘上制作焊料或铜凸点的工艺，用于倒装芯片 |
| Burn-in | 老化测试 | 老炼 | 在高温和较高电压下运行芯片一段时间，提前筛除早期失效品 |
| Bus | 总线 | — | 多个模块共用的一组数据、地址与控制信号，以及它们的通信规则 |
| Bus Functional Model | 总线功能模型 | BFM | 只模拟总线上的读写时序、不实现内部逻辑的验证模型 |
| Cache | 高速缓存 | 缓存 | 容量小、速度快的存储器，保存常用数据的副本以减少访问主存的次数 |
| Cache Coherence | 缓存一致性 | — | 让多个缓存里同一地址的数据保持一致的机制 |
| Carry | 进位 | — | 加法中传给下一位的值 |
| Carry-Lookahead Adder | 超前进位加法器 | — | 提前算出各位的进位、不必逐位等待的加法器，速度比行波进位加法器快 |
| Carry-Save Adder | 进位保留加法器 | CSA | 把三个数压缩成和与进位两个数的加法器，常用在乘法器里 |
| Central Processing Unit | 中央处理器 | CPU | 读取并执行程序指令、控制整个系统运行的处理器 |
| Channel Length | 沟道长度 | — | 晶体管源极与漏极之间的距离，越短通常速度越快 |
| Channel-Length Modulation | 沟道长度调制 | — | 漏极电压升高使有效沟道变短、饱和电流随之增大的现象 |
| Characteristic Impedance | 特性阻抗 | — | 信号沿传输线传播时电压与电流的比值，阻抗不匹配会引起反射 |
| Characterization | 特性分析 | — | 改变电压、频率和温度，测出芯片能正常工作的范围 |
| Charge Pump | 电荷泵 | — | 用开关和电容产生更高电压或负电压的电路；在锁相环里指把相位差转成电流的电路 |
| Chemical Mechanical Polishing | 化学机械抛光 | CMP | 用化学反应配合机械研磨，把晶圆表面磨平的工艺 |
| Chemical Vapor Deposition | 化学气相沉积 | CVD | 让气体在晶圆表面发生反应、生成薄膜的工艺 |
| Chip Scale Package | 芯片级封装 | CSP | 封装面积只比裸片略大（一般不超过 1.2 倍）的小型封装 |
| Chiplet | 芯粒 | 小芯片 | 从大芯片拆分出来的功能裸片，多颗芯粒通过先进封装组成完整系统 |
| Chisel | Chisel 语言 | — | 嵌入在 Scala 里的硬件构造语言，可以生成 Verilog |
| Circuit Description Language | CDL 网表格式 | CDL | 语法接近 SPICE 的晶体管级网表格式，常作为 LVS 的原理图侧输入 |
| Clean | 无违例 | — | 检查完全没有违例，例如“LVS clean” |
| Cleanroom | 洁净室 | 无尘室 | 严格控制空气中微粒数量的晶圆生产环境 |
| Clock | 时钟 | — | 让触发器一起更新的周期性信号 |
| Clock and Data Recovery | 时钟数据恢复 | CDR | 从接收到的串行数据里还原出时钟，并用它采样数据的电路 |
| Clock Buffer | 时钟缓冲器 | — | 专门用来驱动时钟网络的缓冲器，上升与下降延迟比较对称 |
| Clock Distribution | 时钟分布 | — | 把时钟从源头送到各个触发器的网络与方法 |
| Clock Domain | 时钟域 | — | 由同一个时钟驱动的一群触发器 |
| Clock Domain Crossing | 跨时钟域 | CDC | 信号从一个时钟域传到另一个时钟域；行话“过 CDC”指跨域信号经过同步器处理 |
| Clock Gating | 时钟门控 | — | 关掉闲置模块的时钟以节省动态功耗 |
| Clock Generator | 时钟发生器 | — | 产生芯片所需各种时钟的电路，通常包含 PLL 和分频器 |
| Clock Latency | 时钟延迟 | — | 时序约束里描述的时钟到达延迟，分为时钟源到定义点的源延迟，以及定义点到触发器的网络延迟 |
| Clock Skew | 时钟偏斜 | — | 同一个时钟到达不同触发器的时间差 |
| Clock Tree Synthesis | 时钟树综合 | CTS | 用多级缓冲器把时钟送到每一个触发器 |
| Clock Uncertainty | 时钟不确定性 | — | 时序分析时为时钟抖动、时钟偏斜和额外余量预留的时间 |
| Code Coverage | 代码覆盖率 | — | RTL 的每一行与每个分支是否被执行过 |
| Combinational Logic | 组合逻辑 | — | 输出只由当前输入决定的电路 |
| Common-Mode Rejection Ratio | 共模抑制比 | CMRR | 差分放大器的差模增益与共模增益之比，越大越能抑制共模干扰 |
| Comparator | 比较器 | — | 比较两个电压或两个数值的大小并输出结果的电路 |
| Complementary Metal-Oxide-Semiconductor | 互补金属氧化物半导体 | CMOS | NMOS 与 PMOS 成对使用的电路技术 |
| Complex Instruction Set Computer | 复杂指令集计算机 | CISC | 指令种类多、长度不一、单条指令可以完成复杂操作的处理器架构 |
| Complex Programmable Logic Device | 复杂可编程逻辑器件 | CPLD | 由多个可编程逻辑块组成的器件，断电后通常仍保留配置 |
| Composite Current Source | 复合电流源模型 | CCS | 用输出电流随时间变化的波形描述单元的时序模型，比 NLDM 更精确 |
| Congestion | 拥塞 | 塞爆（行话） | 要通过的导线比可用走线轨道还多的区域 |
| Constrained Random Test | 受约束的随机测试 | — | 限制在合法范围内、并偏向边界值的随机测试 |
| Contact | 接触孔 | — | 连接晶体管与第一层金属的金属孔 |
| Content-Addressable Memory | 内容寻址存储器 | CAM | 输入数据、返回匹配地址的存储器，常用于路由查找和 TLB |
| Control and Status Register | 控制与状态寄存器 | CSR | 软件用来配置硬件、读取硬件状态的寄存器 |
| Control Unit | 控制单元 | — | 处理器里根据指令产生各部分控制信号的电路 |
| Controllability | 可控制性 | — | 从芯片引脚把内部节点设成指定值的难易程度 |
| Controlled Collapse Chip Connection | 可控塌陷芯片连接 | C4 | 用焊料凸点把芯片正面朝下直接焊到基板上的倒装连接技术 |
| Convolution | 卷积 | — | 在图像上逐一取一小块区域、和权重做点积的神经网络运算 |
| Coprocessor | 协处理器 | — | 协助主处理器执行特定运算的处理器 |
| Core-limited | 内核受限 | — | 裸片大小由内核电路的面积决定 |
| Corner Case | 边界情况 | — | 很少发生的边界情况 |
| Counter | 计数器 | — | 每来一个时钟或事件就改变一次数值的时序电路 |
| Coupling Capacitance | 耦合电容 | — | 相邻导线之间的寄生电容，是串扰的主要来源 |
| Covered | 已覆盖 | cover 到（行话） | 覆盖率统计中已经测到 |
| Covergroup | 覆盖组 | — | SystemVerilog 里定义功能覆盖率采样内容的结构，由多个覆盖点组成 |
| Critical Dimension | 关键尺寸 | CD | 工艺中需要严格控制的最小图形尺寸 |
| Critical Path | 关键路径 | — | 延迟最长、决定最高频率的路径 |
| Crosstalk | 串扰 | — | 相邻导线通过电容互相干扰 |
| Crystal Oscillator | 晶体振荡器 | 晶振 | 利用石英晶体产生稳定频率的电路，常用作 PLL 的参考时钟 |
| Current Mirror | 电流镜 | — | 按固定比例复制参考电流的电路，常用来为模拟电路提供偏置 |
| Customer-Owned Tooling | 客户自有掩模模式 | COT | 设计公司自己完成物理设计、拥有掩模，并直接与晶圆厂和封测厂合作的业务模式 |
| Customer Sample | 客户样品 | CS；Commercial Sample | 规格与量产品基本一致、供客户做最终认证的样品 |
| Cycle-Based Simulation | 基于周期的仿真 | — | 每个时钟周期只计算一次电路状态的仿真方式，速度快，但看不到周期内的延迟 |
| Cyclic Redundancy Check | 循环冗余校验 | CRC | 在数据后面附加校验码，让接收端能发现传输错误的方法 |
| Damascene Process | 大马士革工艺 | — | 先在介质里刻出沟槽，再填入铜并磨平的金属互连做法 |
| Datapath | 数据通路 | — | 电路中负责搬移和运算数据的部分，与控制逻辑相对 |
| Decap Cell | 去耦电容单元 | — | 填在标准单元空隙里、内部做成电容以稳定局部电源的单元 |
| Decoder | 译码器 | — | 把编码后的输入转换成对应输出的电路，例如把地址变成字线选择信号 |
| Decoupling Capacitor | 去耦电容 | — | 放在单元附近、就近提供瞬时电流的电容 |
| Delay-Locked Loop | 延迟锁定环 | DLL | 调整延迟线，使输出时钟与参考时钟相位对齐的电路 |
| Delta-Sigma Modulator | ΔΣ 调制器 | DSM；Sigma-Delta Modulator | 用过采样和噪声整形把量化噪声推到高频的电路，常用于高精度 ADC |
| Design for Manufacturability | 可制造性设计 | DFM | 在设计阶段调整版图，降低制造波动对良率的影响 |
| Design for Test | 可测性设计 | DFT | 在设计阶段加入让芯片容易被测试的电路 |
| Design Reuse | 设计复用 | — | 在新项目里使用已经验证过的模块或 IP，以缩短开发时间的做法 |
| Design Rule | 设计规则 | — | 晶圆厂规定的几何限制，例如最小线宽与最小间距 |
| Design Rule Check | 设计规则检查 | DRC | 确认版图符合设计规则 |
| Design Technology Co-Optimization | 设计工艺协同优化 | DTCO | 工艺开发与单元、版图设计同时调整，一起改善 PPA 与成本的做法 |
| Design Under Test | 待测设计 | DUT | 被测试平台测试的设计 |
| Detailed Routing | 详细布线 | — | 在全局布线的基础上，决定每条导线的具体轨道、金属层和通孔位置的步骤 |
| Dicing | 划片 | — | 沿划片道把晶圆切成一颗颗裸片的步骤 |
| Die | 裸片 | — | 晶圆上一个个相同的电路单元 |
| Differential Pair | 差分对 | — | 由两个对称的晶体管组成、放大两个输入之差的电路；也指传输差分信号的一对导线 |
| Digital Circuit | 数字电路 | — | 只用 0 和 1 两种逻辑电平表示信息的电路 |
| Digital Signal Processor | 数字信号处理器 | DSP | 针对滤波、变换等信号运算优化的处理器 |
| Digital-to-Analog Converter | 数模转换器 | DAC | 把数字值转换成对应电压或电流的电路 |
| Direct Digital Synthesis | 直接数字频率合成 | DDS | 用相位累加器、波形查找表和 DAC 产生可调频率波形的方法 |
| Direct Memory Access | 直接存储器访问 | DMA | 由专用电路在存储器与外设之间搬移数据，不需要处理器逐个处理 |
| Directed Test | 定向测试 | — | 由工程师挑选特定输入的测试 |
| Domino Logic | 多米诺逻辑 | — | 在动态逻辑后面加上静态反相器、可以逐级串接的高速电路 |
| Doping | 掺杂 | — | 向半导体里加入微量杂质以改变导电特性的做法 |
| Dot Product | 点积 | — | 两串数字逐项相乘再求和，是神经网络的主要运算 |
| Double Data Rate | 双倍数据速率 | DDR | 在时钟的上升沿和下降沿都传输数据的方式，常指采用它的 DRAM 接口 |
| Double Patterning | 双重图形化 | 双重曝光 | 把同一层图形拆到两张掩模上分次成形，以做出更小间距的技术 |
| Drain-Induced Barrier Lowering | 漏致势垒降低 | DIBL | 漏极电压使源端势垒降低、阈值电压随之下降的短沟道现象 |
| Driver | 驱动器 | — | 验证平台里把事务转换成引脚信号、送进待测设计的组件；在电路里指驱动导线或负载的逻辑门 |
| Dry Etching | 干法刻蚀 | — | 用等离子体去除材料的刻蚀方法，方向性好，适合精细图形 |
| Dual In-line Package | 双列直插封装 | DIP | 两侧各有一排引脚、可以插入电路板通孔的封装 |
| Dummy Fill | 虚拟填充 | — | 为了让 CMP 磨得均匀而补上的不通电金属图形 |
| Dump Waves | 导出波形 | dump 波形（行话） | 把仿真的波形存下来用于调试 |
| Duty Cycle | 占空比 | — | 一个周期内信号为高电平的时间比例 |
| Dynamic IR Drop | 动态 IR 压降 | — | 大量单元同时翻转时，电源电压瞬间下降 |
| Dynamic Logic | 动态逻辑 | — | 先用时钟预充电、再由输入决定是否放电的电路，速度快，但对噪声敏感 |
| Dynamic Power | 动态功耗 | — | 信号翻转时对电容充放电所消耗的功率 |
| Dynamic Random-Access Memory | 动态随机存取存储器 | DRAM | 用电容存储电荷来记录数据的存储器，密度高，但需要定期刷新 |
| Dynamic Voltage and Frequency Scaling | 动态电压频率调节 | DVFS | 按当前负载调整电压与频率，以节省功耗的方法 |
| ECO Cell | ECO 单元 | — | 平常是填充单元，只改金属层就能变成逻辑门的单元 |
| Effective Current Source Model | 有效电流源模型 | ECSM | 与 CCS 用途相同、以电流源方式描述单元驱动特性的另一种时序模型 |
| Elaboration | 展开 | — | 工具解析模块实例、参数和生成语句，建立完整设计层次的步骤 |
| Electrical Rule Check | 电气规则检查 | ERC | 检查版图或电路里的电气连接错误，例如悬空的栅极和接错的阱电位 |
| Electrically Erasable Programmable Read-Only Memory | 电可擦除可编程只读存储器 | EEPROM | 可以按字节电擦写、断电后仍保留内容的存储器，常用来存放少量配置数据 |
| Electromagnetic Interference | 电磁干扰 | EMI | 电路发出或受到的电磁能量，影响其他设备或自身正常工作的现象 |
| Electromigration | 电迁移 | EM | 电流长期推动金属原子，造成导线断裂 |
| Electronic Design Automation | 电子设计自动化 | EDA | 设计芯片用的软件工具 |
| Electrostatic Discharge | 静电放电 | ESD | 带电的人或物体接触芯片时的瞬间放电，可能击穿栅氧化层，因此 I/O 附近需要放置保护电路 |
| Elmore Delay | Elmore 延迟 | — | 把每段电阻与其下游电容相乘再求和，用来估算 RC 导线延迟的方法 |
| Embedded System | 嵌入式系统 | — | 装在设备内部、为特定功能服务的计算机系统 |
| Emulator | 硬件仿真器 | — | 把设计映射到专用硬件上运行的验证设备，速度比软件仿真快得多 |
| Encoder | 编码器 | — | 把多个输入状态转换成较少位数编码的电路 |
| Endcap Cell | 端帽单元 | 边界单元 | 放在单元行两端、保护边缘器件并满足工艺规则的单元 |
| Engineering Change Order | 工程变更指令 | ECO | 直接在网表或版图上做的小幅修改 |
| Engineering Sample | 工程样品 | ES | 供内部或早期客户评估功能的样品，特性和规格还可能改变 |
| Epitaxy | 外延 | — | 在单晶衬底上继续生长晶体结构一致的薄膜的工艺 |
| Equalizer | 均衡器 | — | 补偿信道的高频损耗、减少码间干扰的电路 |
| Equivalence Checking | 等价性检查 | — | 用形式化方法证明两个版本的电路功能相同 |
| Errata | 勘误表 | — | 芯片已知问题与规避方法的清单 |
| Error-Correcting Code | 纠错码 | ECC | 在数据里加入冗余位，让接收端能检测并纠正错误的编码 |
| Etching | 刻蚀 | — | 去除晶圆上没有被光刻胶保护的材料、形成图形的工艺 |
| Event-Driven Simulation | 事件驱动仿真 | — | 信号变化时才重新计算受影响电路的仿真方式，多数 RTL 仿真器采用 |
| Extreme Ultraviolet Lithography | 极紫外光刻 | EUV | 使用波长 13.5 nm 光源的光刻技术，用于先进工艺的关键层 |
| Eye Diagram | 眼图 | — | 把许多位的波形叠在一起显示的图，眼睛张得越开，信号质量越好 |
| Fabless | 无晶圆厂设计公司 | — | 设计芯片、但没有自己工厂的公司 |
| Fail | 测试失败 | 挂了（行话） | 某个测试没有通过 |
| Failure Analysis | 失效分析 | FA | 找出芯片失效的位置与原因的工作 |
| False Path | 伪路径 | — | 电路结构上存在、但不需要满足时序要求的路径，分析时可以排除 |
| Fan-in | 扇入 | — | 一个逻辑门的输入数量 |
| Fan-out | 扇出 | — | 一个输出所驱动的输入数量，越大延迟通常越长 |
| FastSPICE | 快速 SPICE 仿真 | — | 简化器件模型并分割电路求解，牺牲部分精度换取速度的晶体管级仿真 |
| Fault Coverage | 故障覆盖率 | — | 假设的故障中，能被测试向量检测到的比例 |
| Fault Model | 故障模型 | — | 把制造缺陷简化成可以分析的假设 |
| Fault Simulation | 故障仿真 | — | 在电路里注入假设的故障，检查测试向量能否发现它的仿真 |
| Field-Programmable Gate Array | 现场可编程门阵列 | FPGA | 内部逻辑可以重新配置的芯片 |
| Filler Cell | 填充单元 | — | 补在单元行的空隙、让结构保持连续的单元 |
| Fin Field-Effect Transistor | 鳍式场效应晶体管 | FinFET | 沟道做成直立的鳍片、栅极从三面包住沟道的晶体管，漏电比平面结构小 |
| Final Test | 成品测试 | FT | 封装完成后对芯片做的量产测试 |
| Finite State Machine | 有限状态机 | FSM | 根据当前状态与输入决定下一个状态的电路 |
| Firmware | 固件 | — | 存放在芯片或设备里、直接控制硬件的软件 |
| First-In First-Out | 先进先出队列 | FIFO | 先写入的数据先读出的缓冲存储器 |
| Flash Memory | 闪存 | Flash | 可以电擦写、断电后仍保留内容的存储器 |
| Flip Chip | 倒装芯片 | — | 把裸片正面朝下、通过凸点直接连接到基板的封装方式 |
| Flip-Flop | 触发器 | flop | 在时钟边沿读入输入并保持住的 1 位存储单元 |
| Floating-Point Unit | 浮点运算单元 | FPU | 专门执行浮点数运算的电路 |
| Floorplan | 布图规划 | — | 决定裸片大小、大模块位置与电源结构的步骤 |
| Focused Ion Beam | 聚焦离子束 | FIB | 用离子束切断或连接芯片内部导线的设备，用于失效分析和修改样片 |
| Formal Verification | 形式验证 | — | 用数学方法证明某个性质对所有输入都成立 |
| Foundry | 晶圆代工 | — | 替客户制造芯片的商业模式 |
| FPGA Prototyping | FPGA 原型验证 | — | 流片前先把设计放进 FPGA，以较高的运行速度验证功能并开发软件 |
| Freeze | 冻结 | — | 冻结之后不能随意修改，例如 RTL freeze |
| Frequency Divider | 分频器 | — | 把输入时钟的频率除以某个倍数后输出的电路 |
| Front End / Back End | 前端／后端 | — | IC 设计里指逻辑设计与验证／物理设计 |
| Front End of Line | 前道工艺 | FEOL | 在晶圆上制作晶体管的工艺阶段；之后制作金属互连的阶段称为后道工艺（BEOL） |
| Full Adder | 全加器 | — | 把两个位和一个进位相加的电路 |
| Full Custom Design | 全定制设计 | — | 由工程师逐个设计晶体管尺寸和版图的方法，常用于模拟电路和存储单元 |
| Full Respin | 全层重新流片 | — | 从底层开始重做所有掩模 |
| Functional Coverage | 功能覆盖率 | — | 规格里的功能与边界情况是否被测到 |
| Functional Test | 功能测试 | — | 施加正常工作时的输入，检查输出是否符合规格的测试 |
| Gate-All-Around | 全环绕栅极晶体管 | GAA | 栅极从四面包住沟道的晶体管，在更先进的工艺里接替 FinFET |
| Gate Array | 门阵列 | GA | 预先做好晶体管阵列，只定制金属层来实现功能的芯片 |
| Gate Count | 门数 | — | 以 NAND2 等效数量表示的电路大小 |
| Gate-Level Simulation | 门级仿真 | GLS | 对综合或布线后的网表做的仿真，可以加上 SDF 延迟来检查时序与复位行为 |
| Gate Oxide | 栅氧化层 | — | 栅极与沟道之间的绝缘薄层 |
| GDSII | GDSII 版图格式 | GDS | 记录集成电路版图的标准文件格式 |
| General-Purpose Input/Output | 通用输入输出 | GPIO | 可以由软件设置方向和电平的通用引脚 |
| Generated Clock | 生成时钟 | — | 由另一个时钟经过分频或倍频产生的时钟，在时序约束里需要单独定义 |
| Glitch | 毛刺 | — | 组合逻辑因各路径延迟不同而短暂出现的错误脉冲 |
| Global Routing | 全局布线 | — | 把芯片划分成网格，为每条导线规划大致路径并评估拥塞的步骤 |
| Graphics Processing Unit | 图形处理器 | GPU | 拥有大量并行运算单元的处理器，用于图形和 AI 计算 |
| Gray Code | 格雷码 | — | 相邻数值只有一位不同的编码，常用来跨时钟域传递异步 FIFO 的指针 |
| Ground Bounce | 地弹 | — | 大量输出同时翻转时，地线电感使芯片内部地电位瞬间波动的现象 |
| Guard Ring | 保护环 | — | 环绕敏感电路或大电流器件的一圈阱或衬底接触，用来隔离噪声并防止闩锁效应 |
| Half Adder | 半加器 | — | 把两个位相加、输出和与进位的电路 |
| Halo | 宏单元隔离区 | Keepout Margin | 环绕宏单元、禁止摆放标准单元的区域，会跟着宏单元一起移动 |
| Handshake | 握手 | — | 先固定数据，再用一个同步过的控制信号通知对方读取的跨时钟域做法 |
| Hard IP | 硬核 IP | — | 以完成的版图交付、绑定特定工艺的 IP |
| Hardware Abstraction Layer | 硬件抽象层 | HAL | 把硬件细节包装成统一接口的软件层，上层程序不必了解具体硬件 |
| Hardware Description Language | 硬件描述语言 | HDL | 用来描述电路的语言，例如 Verilog |
| Hardware Security Module | 硬件安全模块 | HSM | 专门保管密钥并执行加密运算的独立硬件 |
| Hardware/Software Co-Design | 软硬件协同设计 | — | 同时规划硬件与软件的分工，一起优化整个系统的方法 |
| Hardware Thread | 硬件线程 | Hart（RISC-V 用语） | 处理器里能独立取指并执行指令的硬件单位 |
| Hazard | 冒险 | — | 组合逻辑可能产生毛刺的情形；在流水线处理器里指相邻指令之间的冲突 |
| Heat Sink | 散热片 | — | 贴在封装上、帮助把热量散到空气中的金属件 |
| Hierarchical Design | 层次化设计 | — | 把大型芯片分成多个模块分别实现，再在顶层组装的方法 |
| Hierarchy | 层次结构 | — | 模块一层包一层的结构 |
| High Bandwidth Memory | 高带宽存储器 | HBM | 把多颗 DRAM 裸片垂直堆叠、以很宽的接口连接处理器的存储器 |
| High-k Dielectric | 高 K 介质 | High-k | 介电常数高的绝缘材料，用作栅介质时可以做得较厚，从而减少漏电 |
| High-Level Synthesis | 高层次综合 | HLS | 把 C/C++ 等语言写的算法自动转换成 RTL |
| Hold Buffer | 保持时间缓冲器 | 补 hold buffer（行话） | 为了修复 hold 违例而插入的延迟缓冲器 |
| Hold Time | 保持时间 | hold | 时钟边沿之后，数据必须保持不变的时间 |
| Hot Carrier Injection | 热载流子注入 | HCI | 高能载流子打进栅氧化层、使晶体管特性逐渐退化的老化现象 |
| I/O Buffer Information Specification | IBIS 模型 | IBIS | 用电压电流曲线等数据描述 I/O 缓冲器行为的模型格式，用于板级信号完整性仿真 |
| I/O Cell | I/O 单元 | — | 负责芯片内外信号传递与静电保护的单元 |
| Immersion Lithography | 浸没式光刻 | — | 在镜头与晶圆之间充入水，以提高分辨率的光刻技术 |
| Infer a Latch | 意外推断出锁存器 | — | 综合时意外产生锁存器，例如 `case` 没写 `default` |
| Inrush Current | 浪涌电流 | — | 电源开关打开的瞬间，对放完电的电容充电所产生的大电流 |
| Insertion Delay | 插入延迟 | — | 时钟从源头走到触发器的时间 |
| Instance | 实例 | — | 依照模块放进电路里的一份实体 |
| Instantiate | 例化 | — | 放置一个模块的实例 |
| Instruction Decoder | 指令译码器 | — | 把指令编码解析成控制信号的电路 |
| Instruction Set Architecture | 指令集架构 | ISA | 规定处理器支持哪些指令、寄存器和行为的软硬件接口 |
| INT8 | 8 位有符号整数 | — | 8 位有符号整数，能表示 -128 到 127 |
| Integrated Circuit | 集成电路 | IC | 在一片半导体上做出的大量晶体管与导线 |
| Integrated Clock Gating Cell | 集成时钟门控单元 | ICG | 单元库里不会产生毛刺的时钟门控单元 |
| Inter-IC Sound | I2S 接口 | I2S | 用来传输数字音频的串行接口 |
| Inter-Integrated Circuit | I2C 接口 | I2C；IIC | 用数据和时钟两条线连接多个器件的低速串行总线 |
| Inter-Symbol Interference | 码间干扰 | ISI | 前一个符号的波形拖尾影响后一个符号判断的现象 |
| Interconnect | 互连线 | — | 芯片里连接各个器件与模块的金属导线 |
| Interleaving | 交织 | 交错 | 把数据轮流分配到多个通道或存储体，以提高吞吐量的做法 |
| Interposer | 中介层 | — | 位于裸片与封装基板之间、提供高密度连线的薄片 |
| Interrupt | 中断 | IRQ | 外设或内部事件要求处理器暂停当前程序、先去处理它的信号 |
| Inverter | 反相器 | — | 把 0 变成 1、1 变成 0 的最简单逻辑门 |
| Ion Implantation | 离子注入 | — | 把掺杂离子加速后打入晶圆的工艺 |
| IR Drop | IR 压降 | — | 电流流过电源导线的电阻造成的电压下降 |
| Isolation Cell | 隔离单元 | — | 把断电模块的输出固定成已知值的单元 |
| Jitter | 时钟抖动 | Clock Jitter | 同一个地点时钟每一拍之间的时间变化 |
| Joint Test Action Group | JTAG 接口 | JTAG | 测试与调试用的标准接口（IEEE 1149.1） |
| Known Good Die | 已知良好裸片 | KGD | 封装前已经通过测试、确认可以正常工作的裸片 |
| Latch | 锁存器 | — | 时钟在某个电平期间让数据通过的存储单元 |
| Latch-up | 闩锁效应 | — | CMOS 内部的寄生晶闸管被触发，使电源与地之间持续流过大电流的现象，严重时会烧毁芯片 |
| Latency | 延迟（周期数） | — | 从数据进入到结果出来所需的时钟周期数 |
| Launch Edge / Capture Edge | 发射沿／捕获沿 | — | 路径起点触发器送出数据的时钟边沿／终点触发器接收数据的时钟边沿 |
| Layout | 版图 | — | 芯片每一层实际的几何图形 |
| Layout Versus Schematic | 版图与原理图一致性检查 | LVS | 确认版图里的电路和网表一致 |
| Lead Frame | 引线框架 | — | 封装内承载裸片并引出引脚的金属框架 |
| Leakage Power | 漏电功耗 | — | 晶体管关不紧所消耗的功率 |
| LEF / DEF | LEF／DEF 文件格式 | — | 描述单元外框与引脚位置／布局与布线结果的文件格式 |
| Legalization | 布局合法化 | — | 把初步摆放的单元移到合法位置，消除重叠并对齐单元行的步骤 |
| Level Shifter | 电平转换器 | — | 在不同电压的电源域之间转换信号电平的单元 |
| Liberty | Liberty 时序库格式 | LIB | 描述标准单元时序、功耗与面积的文件格式 |
| Linear-Feedback Shift Register | 线性反馈移位寄存器 | LFSR | 把某几位异或后送回输入端的移位寄存器，常用来产生伪随机序列 |
| Lint | 静态代码检查 | — | 不用仿真就能检查 RTL 写法问题的静态工具 |
| Lockup Latch | 锁定锁存器 | — | 插在扫描链中不同时钟域之间、防止移位时发生保持时间违例的锁存器 |
| Logic Analyzer | 逻辑分析仪 | — | 同时采集许多路数字信号、显示时序关系的仪器 |
| Logic Depth | 逻辑深度 | — | 路径上经过的逻辑门级数 |
| Logic Gate | 逻辑门 | — | 按固定规则输出 0 或 1 的基本电路 |
| Logic Synthesis | 逻辑综合 | — | 把 RTL 转成由标准单元组成的网表 |
| Logical Effort | 逻辑努力 | — | 根据逻辑门的结构与负载快速估算延迟、决定门尺寸的方法 |
| Look-Up Table | 查找表 | LUT | 预先存好结果、用输入当地址直接读出的电路，FPGA 用它实现组合逻辑 |
| Loop Filter | 环路滤波器 | — | 锁相环里滤除高频成分、为压控振荡器提供平稳控制电压的电路 |
| Low-Dropout Regulator | 低压差线性稳压器 | LDO | 输入只需略高于输出就能稳压的线性电源电路 |
| Low-k Dielectric | 低 K 介质 | Low-k | 介电常数低的绝缘材料，填在导线之间可以减少寄生电容 |
| Low-Power Design | 低功耗设计 | — | 用时钟门控、电源门控、多电压等手段降低功耗的设计方法 |
| Low-Voltage Differential Signaling | 低压差分信号 | LVDS | 用一对导线上的小幅电压差传输数据的高速接口标准 |
| Macro | 宏单元 | — | 形状固定的大模块，例如 SRAM 与 PLL |
| Magnetoresistive Random-Access Memory | 磁阻随机存取存储器 | MRAM | 用磁性材料的电阻变化存储数据、断电后仍保留内容的存储器 |
| March Test | March 算法 | — | 依次走过每个地址读写的存储器测试方法 |
| Mask Data Preparation | 掩模数据准备 | — | 流片后把 GDS 转成掩模用的数据，包括 OPC |
| Mask / Reticle | 光掩模 | — | 带有一层电路图形的石英板 |
| Mass Production | 量产 | MP | 产品通过认证后，按正式流程大批量生产 |
| Master / Slave | 主设备／从设备 | Manager / Subordinate（AMBA 新用语） | 总线上主动发起传输的一方／响应传输的一方 |
| Mature Node | 成熟工艺节点 | — | 已量产多年、成本较低的工艺世代 |
| Mealy Machine | 米利型状态机 | Mealy 状态机 | 输出由当前状态和输入共同决定的有限状态机 |
| Mean Time Between Failures | 平均故障间隔时间 | MTBF | 平均多久失效一次，用来评估同步器 |
| MEBES | MEBES 掩模格式 | — | 供电子束掩模写入设备使用的图形数据格式 |
| Memory Built-In Self-Test | 存储器内建自测试 | MBIST | 在芯片内测试 SRAM 的控制电路 |
| Memory Compiler | 存储器编译器 | — | 按需求生成 SRAM 模块的工具 |
| Memory Management Unit | 内存管理单元 | MMU | 把虚拟地址转换成物理地址，并检查访问权限的电路 |
| Memory-Mapped I/O | 内存映射 I/O | MMIO | 把外设寄存器放进处理器的地址空间，用普通读写指令访问的方式 |
| Metal Fix | 金属层修正 | — | 只改金属层的修正 |
| Metal-Oxide-Semiconductor Field-Effect Transistor | 金属氧化物半导体场效应晶体管 | MOSFET；MOS 管 | 用栅极电压控制源极与漏极之间电流的晶体管，是数字芯片的基本器件 |
| Metastability | 亚稳态 | meta（行话） | 触发器的输出暂时停在 0 与 1 之间的状态 |
| Metric-Driven Verification | 指标驱动验证 | MDV | 用覆盖率等量化指标规划验证，并判断验证是否完成的方法 |
| Microcontroller | 微控制器 | MCU；单片机 | 把处理器、存储器和外设集成在一起，用于控制设备的芯片 |
| Microprocessor | 微处理器 | — | 把中央处理器做在单颗芯片上的产品 |
| MIM / MOM Capacitor | MIM／MOM 电容 | — | 在两层金属板之间夹薄介质做成的电容／利用相邻金属线侧壁做成的电容 |
| Mode | 模式 | — | 芯片的运行状态，例如正常运算或扫描移位 |
| Module | 模块 | — | Verilog 描述电路的基本单位 |
| Monitor | 监视器 | — | 验证平台里只观察接口信号、并转换成事务供检查的组件 |
| Moore Machine | 摩尔型状态机 | Moore 状态机 | 输出只由当前状态决定的有限状态机 |
| Moore's Law | 摩尔定律 | — | 芯片上的晶体管数量大约每两年翻一倍的经验规律 |
| Multi-Chip Module | 多芯片模组 | MCM | 把多颗裸片装在同一块基板上、封装成一个器件 |
| Multi-Corner Multi-Mode | 多工艺角多模式分析 | MCMM | 在所有模式与工艺角的组合下分析时序 |
| Multi-Project Wafer | 多项目晶圆 | MPW | 多个设计共用掩模与晶圆流片，分摊费用 |
| Multi-Threshold CMOS | 多阈值 CMOS | MTCMOS | 同时使用高、低阈值电压的晶体管，兼顾速度与漏电的技术 |
| Multicycle Path | 多周期路径 | MCP | 设计上允许用多个时钟周期完成的路径，需要在时序约束里声明 |
| Multiplexer | 多路选择器 | MUX | 根据选择信号让其中一个输入通过的电路 |
| Multiplier | 乘法器 | — | 计算两数乘积的组合逻辑 |
| Multiply-Accumulate Unit | 乘累加单元 | MAC | 两数相乘后加进累加器的单元 |
| N-well | N 阱 | — | 在 P 型衬底上做出的 N 型区域，PMOS 放在其中 |
| NAND2 Equivalent | NAND2 等效门数 | — | 以两输入 NAND 的面积为单位表示的电路大小 |
| Negative Bias Temperature Instability | 负偏压温度不稳定性 | NBTI | PMOS 长期在负栅压和高温下工作，阈值电压逐渐漂移的老化现象 |
| Netlist | 网表 | — | 单元与单元之间连线的清单 |
| Network on Chip | 片上网络 | NoC | 用路由器和数据包连接芯片内各模块的互连方式，适合模块很多的 SoC |
| Neural Processing Unit | 神经网络处理器 | NPU | 专门执行神经网络运算的芯片或模块 |
| NMOS / PMOS | NMOS／PMOS 晶体管 | — | 栅极为 1 时导通／栅极为 0 时导通的晶体管 |
| Noise Margin | 噪声容限 | — | 信号受到干扰后，仍能被正确识别为 0 或 1 的电压余量 |
| Non-blocking Assignment | 非阻塞赋值 | — | Verilog 的 `<=`，所有更新在同一个时间点一起生效 |
| Non-Default Rule | 非默认布线规则 | NDR | 对时钟等关键导线采用更宽线宽或更大间距的布线规则 |
| Non-Recurring Engineering | 一次性工程费用 | NRE | 开发一颗芯片时只发生一次的费用，例如设计、掩模与测试开发 |
| Non-Volatile Memory | 非易失性存储器 | NVM | 断电后仍保留内容的存储器，例如闪存和 OTP |
| Nonlinear Delay Model | 非线性延迟模型 | NLDM | 用输入转换时间和输出负载查表得到延迟的时序模型 |
| OASIS | OASIS 版图格式 | — | 比 GDSII 更精简的版图文件格式 |
| Observability | 可观测性 | — | 从芯片引脚看到内部节点取值的难易程度 |
| On-Chip Clock Controller | 片上时钟控制器 | OCC | 扫描移位时使用慢速测试时钟、捕获时切换到 PLL 高速时钟脉冲的电路，用于全速测试 |
| On-Chip Variation | 片上偏差 | OCV | 同一颗芯片上不同位置的器件特性差异 |
| One-Time Programmable Memory | 一次性可编程存储器 | OTP | 只能写入一次、断电后仍保留内容的存储器，常用来存放校准值、密钥或芯片编号 |
| Operational Amplifier | 运算放大器 | 运放；Op Amp | 增益很高的差分放大器，配合反馈可以完成放大、积分等功能 |
| Optical Proximity Correction | 光学邻近效应修正 | OPC | 修改掩模图形，补偿曝光时的变形 |
| Optimized Away | 被优化掉 | 被 optimize 掉（行话） | 被综合工具删掉，例如输出没有连接的寄存器 |
| Oscilloscope | 示波器 | — | 显示电压随时间变化波形的仪器 |
| Outsourced Semiconductor Assembly and Test | 封装测试厂 | OSAT | 提供封装与测试服务的公司 |
| Overflow | 溢出 | — | 运算结果超出位宽能表示的范围 |
| Oxidation | 氧化 | — | 让硅与氧气或水汽反应、在表面长出二氧化硅的工艺 |
| Package | 封装 | — | 保护裸片，并把焊盘连接到电路板的外壳与基板 |
| Package on Package | 叠层封装 | PoP | 把一个封装叠在另一个封装上面的做法，常见于手机处理器与内存 |
| Pad-limited | 焊盘受限 | — | 裸片大小由焊盘的数量决定 |
| Parasitic Capacitance | 寄生电容 | — | 导线与器件之间自然存在、并非有意设计的电容 |
| Parasitic Extraction | 寄生参数提取 | LPE；抽 RC（行话） | 从版图算出每条导线的电阻与电容 |
| Partial Product | 部分积 | — | 乘法中，乘数的一个位乘上被乘数的结果 |
| Partitioning | 划分 | — | 把大型设计切成多个较小部分、以便分别处理的步骤 |
| Pass Transistor Logic | 传输管逻辑 | — | 让信号直接通过晶体管的源极和漏极传递、以减少晶体管数量的电路 |
| Passivation | 钝化 | — | 在芯片最上层覆盖保护膜、隔绝湿气与刮伤的工艺 |
| Peak Performance | 峰值算力 | — | 所有运算单元都在工作时的理论最高性能 |
| Performance, Power, Area | 性能、功耗、面积 | PPA | 评估设计的三个基本指标 |
| Periodic Steady-State Analysis | 周期稳态分析 | PSS | 直接求出电路周期性稳定波形的仿真方法，常用于振荡器和混频器 |
| Peripheral Component Interconnect Express | PCIe 接口 | PCIe | 以差分串行通道连接处理器与显卡、固态硬盘等设备的高速接口 |
| Phase Detector | 鉴相器 | — | 比较两个信号相位差的电路，是锁相环的组成部分 |
| Phase-Locked Loop | 锁相环 | PLL | 把参考时钟倍频成芯片内部时钟的模拟电路 |
| Phase Noise | 相位噪声 | — | 振荡器输出相位的随机波动，以频域方式表示，与时钟抖动对应 |
| Photolithography | 光刻 | Lithography | 用光把掩模上的图形转移到晶圆光刻胶上的工艺 |
| Photoresist | 光刻胶 | — | 受光照后溶解特性会改变的感光材料 |
| Physical Design | 物理设计 | — | 把网表变成版图的过程，包括布图规划、布局、时钟树综合与布线 |
| Physical Vapor Deposition | 物理气相沉积 | PVD | 用溅射或蒸发的方式把材料沉积到晶圆表面的工艺 |
| Physical Verification | 物理验证 | — | 流片前对版图做的检查，主要包括 DRC、LVS 与 ERC |
| Pin Multiplexing | 引脚复用 | Pinmux | 让同一个引脚可以切换成不同功能的做法 |
| Pipeline | 流水线 | — | 用触发器把一段长运算切成好几段；行话“切一刀”指插入一级流水线 |
| Placement | 布局 | — | 决定每一个标准单元位置的步骤 |
| Placement and Routing | 布局布线 | PnR；P&R；APR | 决定单元位置并用金属导线把它们连接起来的步骤 |
| Placement Blockage | 布局阻挡 | — | 划定一块区域、禁止或限制在其中摆放标准单元的设置 |
| Polysilicon | 多晶硅 | poly | 由许多小晶粒组成的硅材料，长期用来制作晶体管的栅极 |
| Post-Silicon Validation | 硅后验证 | — | 芯片回来后，在真正的芯片上做的验证 |
| Power Delivery Network | 供电网络 | PDN | 从稳压器经电路板、封装到芯片内部晶体管的整条供电路径 |
| Power Domain | 电源域 | — | 可以独立开关电源的区域 |
| Power Gating | 电源门控 | — | 切断闲置模块的电源以节省漏电 |
| Power Grid | 电源网络 | — | 把电源送到每一个单元的导线网络 |
| Power Integrity | 电源完整性 | PI | 供电电压在负载变化时仍保持在允许范围内的程度 |
| Power-On Reset | 上电复位 | POR | 电源达到稳定之前让芯片保持复位状态的电路 |
| Power Ring / Power Stripe | 电源环／电源条 | — | 环绕内核的粗电源线／上层金属平行的电源线 |
| Power Supply Rejection Ratio | 电源抑制比 | PSRR | 衡量电路抑制电源波动、使其不影响输出的能力，数值越大越好 |
| Printed Circuit Board | 印制电路板 | PCB | 承载并连接芯片与其他元器件的板子 |
| Priority Encoder | 优先编码器 | — | 多个输入同时有效时，只输出优先级最高者编号的电路 |
| Probe Card | 探针卡 | — | 晶圆测试时用许多细针接触焊盘、连接测试机与裸片的装置 |
| Process Corner | 工艺角 | PVT corner | 工艺、电压、温度极端值组合出的分析条件 |
| Process Design Kit | 工艺设计套件 | PDK | 晶圆厂提供给设计者的设计规则与电学模型 |
| Process Simulation | 工艺仿真 | — | 用软件计算离子注入、扩散、刻蚀等步骤之后的器件结构 |
| Programmable Logic Device | 可编程逻辑器件 | PLD | 出厂后可以由用户配置逻辑功能的器件统称 |
| Propagation Delay | 传播延迟 | — | 从输入变化到输出跟着变化所需的时间 |
| Pulse-Width Modulation | 脉冲宽度调制 | PWM | 改变脉冲的占空比来控制平均电压或功率的方法 |
| Punch-Through | 穿通 | — | 沟道过短时源极与漏极的耗尽区相连、栅极无法关断电流的现象 |
| Quad Flat No-lead Package | 方形扁平无引脚封装 | QFN | 用底部四周的金属触点代替外伸引脚的扁平封装 |
| Quad Flat Package | 方形扁平封装 | QFP | 四边都有外伸引脚的扁平封装 |
| Quad Serial Peripheral Interface | 四线 SPI 接口 | QSPI | 把 SPI 的数据线增加到四条以提高速度，常用来连接外部 Flash |
| Quantization | 量化 | — | 把浮点数换成位数较少的整数来计算 |
| Race Condition | 竞争条件 | 竞争 | 结果取决于多个信号或进程先后顺序的情形，例如仿真里同一时刻的读写次序不确定 |
| Radiation Hardening | 抗辐射加固 | — | 让芯片能在太空等辐射环境下正常工作的设计或工艺方法 |
| Random Seed | 随机种子 | seed | 决定随机测试输入的初始值，用来复现测试 |
| Read-Only Memory | 只读存储器 | ROM | 正常工作时只能读取、断电后仍保留内容的存储器，常用来存放启动代码 |
| Redistribution Layer | 重布线层 | RDL | 把焊盘引到其他位置的附加金属层，用于倒装芯片和先进封装 |
| Reduced Instruction Set Computer | 精简指令集计算机 | RISC | 指令简单、格式规整、容易做成流水线的处理器架构 |
| Redundancy Repair | 冗余修复 | — | 用备用的存储单元取代坏掉的存储单元 |
| Reference Model | 参考模型 | golden；golden model | 按照规格算出正确答案的软件模型 |
| Register | 寄存器 | — | 由多个触发器组成、存放多位数据的单元 |
| Register Map | 寄存器映射表 | — | 列出每个寄存器的地址、名称与用途，固件据此编写驱动程序 |
| Register Transfer Level | 寄存器传输级 | RTL | 以寄存器之间的数据搬移来描述电路的抽象层级 |
| Regression Test | 回归测试 | regression | 定期重跑所有测试，确认修改没有弄坏原有功能 |
| Reliability | 可靠性 | — | 芯片在规定条件和寿命期内持续正常工作的能力 |
| Required Time | 要求时间 | — | 为了满足时序要求，信号必须到达某一点的时限 |
| Reset | 复位 | — | 让电路回到已知初始状态的信号 |
| Reset Domain Crossing | 跨复位域 | RDC | 信号从一个复位域传到另一个复位域；两边的异步复位不同时生效时，可能造成亚稳态 |
| Reset Synchronizer | 复位同步器 | — | 让复位的解除对齐时钟边沿的电路 |
| Ring Oscillator | 环形振荡器 | — | 由奇数级反相器首尾相接构成的振荡电路，常用来监测工艺快慢 |
| Ripple Carry Adder | 行波进位加法器 | — | 进位一位一位往上传的加法器 |
| RISC-V | RISC-V 指令集架构 | — | 开放、可免费使用的精简指令集架构 |
| Root of Trust | 信任根 | RoT | 系统安全的起点，后续的启动验证和密钥保护都以它为依据 |
| Routing | 布线 | — | 用金属导线连接单元的步骤 |
| Routing Track | 布线轨道 | Track | 布线时放置导线的等间距参考线，轨道数量决定可用的布线资源 |
| Sample and Hold | 采样保持电路 | — | 在某一时刻取得模拟电压并保持不变、供 ADC 转换的电路 |
| Samples Are Back | 样片回片 | — | 第一批芯片送回实验室 |
| Saturation | 饱和 | — | 溢出时停在最大值或最小值 |
| Scan Chain | 扫描链 | — | 测试模式下串接成移位寄存器的触发器 |
| Scan Compression | 扫描压缩 | — | 用少数引脚驱动大量扫描链的电路 |
| Scan Flip-Flop | 扫描触发器 | — | 前面多了一个多路选择器、可以串进扫描链的触发器 |
| Scanning Electron Microscope | 扫描电子显微镜 | SEM | 用电子束扫描样品表面成像的显微镜，用来观察和测量微小图形 |
| Schematic | 原理图 | 电路图 | 用符号和连线表示电路结构的图 |
| Schmitt Trigger | 施密特触发器 | — | 上升与下降的翻转阈值不同的电路，能避免缓慢或带噪声的输入反复翻转 |
| Scoreboard | 计分板 | — | 验证平台里比较实际输出与预期结果的组件 |
| Scribe Line | 划片道 | — | 裸片之间留给切割与测试结构的区域 |
| SDC | SDC 时序约束格式 | Synopsys Design Constraints | 常用的时序约束文件格式 |
| Seal Ring | 密封环 | Edge Seal | 沿着裸片边缘、防止裂纹与湿气进入电路的金属墙 |
| Semi-Custom Design | 半定制设计 | — | 使用预先设计好的标准单元或门阵列来实现电路的方法 |
| Sense Amplifier | 灵敏放大器 | — | 把位线上的微小电压差放大成完整逻辑电平的电路 |
| Sequencer | 序列发生器 | — | UVM 里负责把激励序列依次交给驱动器的组件 |
| Sequential Logic | 时序逻辑 | — | 含有存储单元、输出也和过去状态有关的电路 |
| Serial Peripheral Interface | SPI 接口 | SPI | 用时钟、片选和两条数据线连接外设的同步串行接口 |
| Serializer/Deserializer | 串行器／解串器 | SerDes | 把并行数据转成高速串行数据发送，并在接收端还原的电路 |
| Setup Time | 建立时间 | setup | 时钟边沿之前，数据必须稳定的时间 |
| Shallow Trench Isolation | 浅沟槽隔离 | STI | 在晶体管之间刻出浅沟槽并填入氧化物，使它们彼此绝缘的结构 |
| Sheet Resistance | 方块电阻 | — | 薄层材料上一个正方形区域的电阻，乘以长宽比就得到导线电阻 |
| Shielding | 屏蔽 | — | 在敏感导线旁放接地线以减少串扰 |
| Shift Register | 移位寄存器 | — | 由触发器串接而成、每个时钟把数据移动一位的电路 |
| Shmoo Plot | Shmoo 图 | shmoo | 以电压和频率为两轴，标出芯片能否正常工作的图 |
| Short-Channel Effect | 短沟道效应 | — | 沟道缩短后，栅极控制力减弱所引起的各种现象的统称 |
| Short-Circuit Power | 短路功耗 | — | 输入翻转途中 NMOS 与 PMOS 短暂同时导通所消耗的功率 |
| Shuttle | MPW 班次 | — | 多项目晶圆（MPW）的一次流片班次 |
| Side-Channel Analysis | 侧信道分析 | SCA | 通过测量功耗、电磁辐射或时间等信息推断芯片内部密钥的方法 |
| Sign Extension | 符号扩展 | — | 有符号数加宽时，把最高位复制到新的位 |
| Signal Integrity | 信号完整性 | SI | 信号在串扰与噪声下仍保持正确的程度 |
| Signal-to-Noise Ratio | 信噪比 | SNR | 信号功率与噪声功率的比值 |
| Signed / Unsigned | 有符号数／无符号数 | — | 能不能表示负数的两种位解读方式 |
| Signoff | 签核 | — | 流片前逐项确认并由负责人正式核准；也指某一项检查正式通过 |
| Silicide | 硅化物 | — | 硅与金属反应形成的低阻材料，用来降低栅极和源漏区的电阻 |
| Silicon Intellectual Property | 硅知识产权 | IP | 可以授权放进芯片里的电路模块 |
| Silicon on Insulator | 绝缘体上硅 | SOI | 在绝缘层上的薄硅层里制作晶体管的技术，可以减少寄生电容与漏电 |
| Simulation | 仿真 | — | 用软件计算电路在给定输入下的行为 |
| Simulation Program with Integrated Circuit Emphasis | SPICE 仿真程序 | SPICE | 求解晶体管级电路的电压与电流，精度高但速度慢的仿真程序 |
| Simultaneous Switching Output / Noise | 同时开关输出／噪声 | SSO；SSN | 多个 I/O 同时翻转的情形／由此在电源和地上引起的噪声 |
| Single Event Upset | 单粒子翻转 | SEU | 高能粒子打中芯片，使存储单元或触发器的值改变的现象 |
| Single Instruction, Multiple Data | 单指令多数据 | SIMD | 用一条指令同时处理多个数据的并行方式 |
| SKILL | SKILL 语言 | — | Cadence 工具使用的脚本语言，源自 Lisp |
| Slack | 时序裕量 | — | 最晚必须到达的时间减去实际到达的时间；行话“slack 爆了”指 slack 为负且差很多 |
| Smoke Test | 冒烟测试 | — | 最基本、跑得最快的测试，确认没有大问题 |
| Soft IP | 软核 IP | — | 以 RTL 等可综合形式交付、可以移植到不同工艺的 IP |
| Spare Cell | 备用单元 | — | 预先撒在版图里、供之后修改使用的单元 |
| Specification | 规格书 | spec | 描述芯片功能、性能、接口与限制的文档 |
| Spectrum Analyzer | 频谱分析仪 | — | 显示信号在各个频率上能量大小的仪器 |
| SPEF | SPEF 寄生参数格式 | — | 记录寄生电阻与电容的文件格式 |
| Stackup | 金属叠层 | — | 某个工艺选用的金属层数、各层厚度与介质的组合 |
| Standard Cell | 标准单元 | — | 预先设计好、高度统一、可以并排摆放的逻辑门或触发器 |
| Standard Cell Library | 标准单元库 | — | 高度一致、特性已测好的逻辑门与触发器集合 |
| Standard Delay Format | SDF 延迟格式 | SDF | 记录单元与连线延迟的文件格式，用于带时序的门级仿真 |
| Static Power | 静态功耗 | — | 电路不翻转时仍然消耗的功率，主要来自漏电 |
| Static Random-Access Memory | 静态随机存取存储器 | SRAM | 芯片上常用的存储器，每个位通常用 6 个晶体管 |
| Static Timing Analysis | 静态时序分析 | STA | 不需要输入激励，检查每一条路径时序的方法 |
| Stepper | 步进光刻机 | — | 每次曝光一小块区域、再移动到下一块，直到曝光完整片晶圆的光刻设备 |
| Stepping | 芯片版本 | A0、A1、B0 等版本代号 | 修正设计后的芯片版本代号，例如 A0、A1 |
| Strap Pin | 配置引脚 | — | 复位时读取电平、用来决定芯片启动方式的引脚 |
| Stuck-at Fault | 固定型故障 | — | 假设某个信号固定在 0 或 1 的故障模型 |
| Substrate | 衬底 | — | 制作晶体管的硅片基底；在封装里指承载裸片的基板 |
| Subthreshold Leakage | 亚阈值漏电 | — | 栅极电压低于阈值时，源极与漏极之间仍然流过的微小电流 |
| Surface-Mount Technology | 表面贴装技术 | SMT | 把元器件直接焊在电路板表面、不需要插孔的组装技术 |
| Switched Capacitor | 开关电容电路 | — | 用开关周期性地对电容充放电来等效电阻的电路，常用于滤波器和 ADC |
| Synchronizer | 同步器 | — | 让跨时钟域的信号安全进入新时钟域的电路 |
| Synchronous Logic | 同步逻辑 | 同步电路 | 所有触发器都由时钟统一控制更新时刻的电路 |
| System in Package | 系统级封装 | SiP | 把多颗不同功能的裸片和元器件装进同一个封装、组成完整系统的做法 |
| System on Chip | 片上系统 | SoC | 把处理器、存储器、接口等整合在一起的单颗芯片 |
| SystemC | SystemC 语言 | — | 以 C++ 类库形式提供的系统级建模与仿真语言（IEEE 1666） |
| SystemVerilog Assertions | SystemVerilog 断言 | SVA | SystemVerilog 里用来描述和检查信号时序关系的断言语法 |
| Tap Cell | 阱接触单元 | — | 只含阱接触和衬底接触、没有逻辑功能的单元；很多单元库的标准单元自身不带这些接触，需要按设计规则另外插入 |
| Tape-out | 流片 | TO | 把签核完成的设计正式交给晶圆厂 |
| Technology Computer-Aided Design | 半导体工艺与器件仿真 | TCAD | 用物理模型计算半导体工艺结果和器件特性的软件与方法 |
| Technology Node | 工艺节点 | — | 工艺世代的名称，例如 28 nm；先进工艺里的数字已不等于实际线宽 |
| Temperature Inversion | 温度反转 | — | 低温时电路反而变慢的现象 |
| Test Access Port | 测试访问端口 | TAP | JTAG 标准里用来控制测试逻辑的接口与状态机 |
| Test Key | 测试键 | — | 晶圆厂放在划片道上、用来确认工艺结果的测试结构 |
| Test Pattern | 测试向量 | Test Vector | 测试时施加的一组输入，以及对应的预期输出 |
| Testbench | 测试平台 | TB | 送入输入并检查输出的验证程序 |
| Thermal Resistance | 热阻 | — | 每消耗 1 W 功率所造成的温升，用来估算芯片温度 |
| Threshold Voltage | 阈值电压 | Vt | 让晶体管导通所需的最低栅极电压 |
| Through-Silicon Via | 硅通孔 | TSV | 垂直穿过硅片、连接上下两面的导电通孔，用于三维堆叠 |
| Throughput | 吞吐量 | — | 每个时钟周期能完成的工作量 |
| Tie Cell | 固定电平单元 | Tie-High；Tie-Low | 输出固定为 1 或 0 的单元，代替把栅极直接接到电源或地的做法，以保护栅氧化层 |
| Time-Dependent Dielectric Breakdown | 经时介质击穿 | TDDB | 绝缘层长期承受电场后逐渐损坏、最终导通的老化现象 |
| Timing Closure | 时序收敛 | 收 timing（行话） | 反复修正，直到没有时序违例 |
| Timing Constraints | 时序约束 | — | 描述时钟与输入输出时序要求的设置 |
| Timing Corner | 时序角 | — | 做时序分析时选用的一组工艺、电压、温度与互连线条件 |
| Timing Path | 时序路径 | — | 从触发器时钟端或输入端口出发、经过组合逻辑、到触发器数据端或输出端口为止的路径 |
| Toggle Rate | 翻转率 | — | 信号翻转的频繁程度，用来估算功耗 |
| Tool Command Language | Tcl 语言 | Tcl | EDA 工具普遍支持的脚本语言 |
| Top-Down Design | 自顶向下设计 | — | 先确定系统规格与架构，再逐层细化到模块和电路的方法 |
| Total Negative Slack | 总负时序裕量 | TNS | 所有违例路径的负 slack 总和 |
| Transistor | 晶体管 | — | 用一个端子的电压或电流控制另外两端电流的半导体器件 |
| Transition Fault | 跳变故障 | — | 信号在一个时钟周期内来不及改变的故障模型 |
| Transition Time | 转换时间 | Slew | 信号在高低电平之间切换所花的时间，过长会增加延迟和功耗 |
| Translation Lookaside Buffer | 转译后备缓冲器 | TLB；快表 | 缓存虚拟地址与物理地址对应关系、加快地址转换的小型存储器 |
| Transmission Gate | 传输门 | — | 由 NMOS 与 PMOS 并联而成的开关，可以完整传递 0 和 1 |
| Tri-State Buffer | 三态缓冲器 | — | 除了 0 和 1，还能输出高阻态的缓冲器，让多个电路共用一条线 |
| True Random Number Generator | 真随机数发生器 | TRNG | 利用热噪声等物理现象产生随机数的电路 |
| Truth Table | 真值表 | — | 列出所有输入组合与输出的表 |
| Turnkey Service | 一站式服务 | 交钥匙服务 | 由一家供应商代为处理流片、封装、测试与交货的服务 |
| Two's Complement | 补码 | — | 数字电路最常用的负数表示法 |
| Unified Power Format | 统一功耗格式 | UPF | 描述电源域与低功耗设计意图的标准格式（IEEE 1801） |
| Uniquify | 唯一化 | — | 为多次例化的模块各建一份独立副本，让工具能分别优化 |
| Universal Asynchronous Receiver/Transmitter | 通用异步收发器 | UART | 不需要共用时钟、靠双方约定波特率来传输的串行接口 |
| Universal Chiplet Interconnect Express | UCIe 接口 | UCIe | 连接同一封装内各芯粒（chiplet）的开放互连标准 |
| Universal Serial Bus | 通用串行总线 | USB | 连接计算机与外设的通用接口标准 |
| Universal Verification Methodology | 通用验证方法学 | UVM | 业界标准的验证方法学（IEEE 1800.2） |
| Useful Skew | 有用偏斜 | — | 刻意安排、让慢路径借时间的时钟偏斜 |
| Utilization | 利用率 | — | 标准单元占内核可摆放面积的比例 |
| Value Change Dump | VCD 波形格式 | VCD | 只记录信号变化时刻与数值的仿真波形文件格式 |
| Verification | 验证 | — | 证明设计按规格工作的工作 |
| Verification IP | 验证 IP | VIP | 预先写好、用来产生和检查某种标准协议的可复用验证组件 |
| Verification Plan | 验证计划 | — | 从规格逐条写出的验证项目清单 |
| Verilog-AMS | Verilog-AMS 语言 | — | 在 Verilog 基础上加入模拟信号描述的混合信号建模语言 |
| Verilog Procedural Interface | Verilog 程序接口 | VPI | 让 C 等外部程序读写仿真中信号的标准接口 |
| Verilog / SystemVerilog | Verilog／SystemVerilog 语言 | — | 最常用的硬件描述语言（IEEE 1364／IEEE 1800） |
| Very-Large-Scale Integration | 超大规模集成电路 | VLSI | 在一颗芯片上集成大量晶体管的技术，也泛指这类芯片的设计 |
| Very Long Instruction Word | 超长指令字 | VLIW | 由编译器把多个操作打包成一条长指令、并行执行的处理器架构 |
| VHSIC Hardware Description Language | VHDL 语言 | VHDL | 与 Verilog 并列的常用硬件描述语言（IEEE 1076） |
| Via | 通孔 | — | 连接上下两层金属的金属孔 |
| Violation | 违例 | — | 检查中不符合要求的项目，例如 setup 违例 |
| Virtual Clock | 虚拟时钟 | — | 不对应设计里任何引脚、只用来描述外部接口时序的时钟 |
| Virtual Prototype | 虚拟原型 | — | 用软件模型模拟整颗芯片，让软件团队在芯片完成前就能开始开发 |
| Voltage-Controlled Oscillator | 压控振荡器 | VCO | 输出频率随控制电压改变的振荡电路，是锁相环的核心 |
| Wafer | 晶圆 | — | 用来制造芯片的圆形半导体薄片，一片上可以做出许多裸片 |
| Wafer Fabrication | 晶圆制造 | — | 在晶圆上反复进行沉积、光刻、刻蚀等步骤，做出电路的过程 |
| Wafer Inspection | 晶圆检测 | — | 制造过程中检查晶圆表面缺陷与图形异常的步骤 |
| Wafer-Level Packaging | 晶圆级封装 | WLP | 在晶圆切割之前就完成大部分封装步骤的技术 |
| Wafer Lot | 晶圆批次 | Lot | 一起投入生产、经历相同工艺步骤的一组晶圆，通常为 25 片 |
| Wafer Test | 晶圆测试 | CP；中测 | 封装之前直接在晶圆上测试每颗裸片的步骤 |
| Wafer Thinning | 晶圆减薄 | — | 从背面把晶圆磨薄，以便封装或堆叠的工艺 |
| Waiver | 豁免 | waive | 经过分析与核准、刻意不修正的违例 |
| Wallace Tree | 华莱士树 | — | 用多层压缩器并行相加部分积、缩短乘法延迟的结构 |
| Waveform | 波形 | — | 仿真时信号随时间变化的记录，常存成 VCD 文件 |
| Weight | 权重 | — | 神经网络训练出来、和激活值相乘的参数 |
| Wet Etching | 湿法刻蚀 | — | 用化学溶液去除材料的刻蚀方法，成本低，但会向侧面腐蚀 |
| Wire Bonding | 引线键合 | 打线 | 用细金属线把裸片焊盘连接到封装引脚的方法 |
| Wire Load Model | 线负载模型 | WLM | 布局之前按扇出估算导线电阻与电容的统计模型 |
| Wishbone | Wishbone 总线 | — | 开源硬件社区常用的片上总线规范 |
| Word Line | 字线 | wordline | 存储阵列里用来选中同一行单元的控制线 |
| Work in Process | 在制品 | WIP | 已经投入生产线、还没有完成的晶圆 |
| Workaround | 规避方案 | — | 用固件或软件避开硬件的错误 |
| Worst Negative Slack | 最差负时序裕量 | WNS | 所有路径中最差的 slack |
| Wrap-around | 回绕 | — | 溢出时从最大值直接跳到最小值 |
| Yield | 良率 | — | 合格裸片占全部裸片的比例 |
