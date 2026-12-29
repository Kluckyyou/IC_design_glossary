# IC 设计词表

本词表共 325 条，以 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 发布：须署名，不得用于商业目的，改编后须以相同许可分享。

- **改编的 218 条**：来自 [《IC 設計概論 / Introduction to IC Design》](https://github.com/chenwei810/IC_Design_Introduction)（Copyright (c) 2026 the authors and contributors，CC BY-NC-SA 4.0）的[附錄 A 術語總表](https://github.com/chenwei810/IC_Design_Introduction/blob/d621781e2d5908afdb541466edb5685c2eb0834e/zh-TW/appendix/glossary.md)和[附錄 B 設計現場行話](https://github.com/chenwei810/IC_Design_Introduction/blob/d621781e2d5908afdb541466edb5685c2eb0834e/zh-TW/appendix/jargon.md)。所做修改：合并两个附录；转换为简体中文和大陆常用术语；调整部分说明的措辞；补充少量别称；删去章节栏和例句。
- **自行撰写的 107 条**：译名和说明均为独立撰写。选词时参考了 [jun1okamura 的用語集](https://github.com/jun1okamura/glossary_semiconductor_design_terms_for_beginners)、[PTI](https://www.pti-inc.com/glossary/topics/ic-design-eda/) 和 [Avnet ASIC](https://www.avnet-asic.com/glossary/) 词表中的术语名称，未使用其释义。

“缩写/别称”一栏中，“（台）”表示台湾用语，“（行话）”表示口头说法，“—”表示没有。

| 英文 | 中文 | 缩写/别称 | 说明 |
|---|---|---|---|
| Accumulator | 累加器 | — | 不断把新的乘积加进总和，并记住总和的寄存器 |
| Activation | 激活值 | 活化值（台） | 神经网络每一层的输入数据 |
| Adder | 加法器 | — | 把两个二进制数相加的组合逻辑 |
| Advanced eXtensible Interface | AXI 总线 | AXI | AMBA 中面向高性能的总线协议，读写通道彼此独立，支持突发传输和乱序完成 |
| Advanced High-performance Bus | AHB 总线 | AHB | AMBA 中的流水线式总线，常用来连接处理器、存储器与 DMA |
| Advanced Microcontroller Bus Architecture | AMBA 总线标准 | AMBA | Arm 制定的片上互连标准系列，包括 APB、AHB 和 AXI |
| Advanced Node | 先进工艺节点 | 先進製程（台） | 处于业界前沿的工艺世代，密度高、速度快，但掩模与设计成本也高 |
| Advanced Peripheral Bus | APB 总线 | APB | AMBA 中结构最简单的总线，用来访问 UART、定时器等低速外设的寄存器 |
| Analog and Mixed-Signal | 模拟与混合信号 | AMS；類比與混合訊號（台） | 模拟电路，以及同时包含模拟与数字电路的设计类型 |
| Analog Front End | 模拟前端 | AFE；類比前端（台） | 位于传感器或天线与数字电路之间，负责放大、滤波和转换信号的电路 |
| Analog-to-Digital Converter | 模数转换器 | ADC；類比數位轉換器（台） | 把连续变化的电压转换成数字值的电路 |
| Antenna Effect | 天线效应 | — | 制造时长金属线收集电荷，损伤所连接的栅极 |
| Application-Specific Integrated Circuit | 专用集成电路 | ASIC；特定應用積體電路（台） | 为特定用途设计和制造的芯片 |
| Architecture Model | 架构模型 | — | 写 RTL 之前，用软件模拟数据流与性能的模型 |
| ASIC Design Flow | ASIC 设计流程 | — | 从规格、RTL、验证、综合到物理设计与流片的整套步骤 |
| Assertion | 断言 | — | 写在设计或测试平台里、永远必须成立的规则 |
| Asynchronous FIFO | 异步 FIFO | 非同步 FIFO（台） | 在两个时钟域之间安全传递大量数据的队列 |
| Asynchronous Reset | 异步复位 | 非同步重置（台） | 不必等时钟就立刻生效的复位 |
| At-speed Test | 全速测试 | — | 用正常工作频率捕获结果，找出延迟类缺陷的测试 |
| Automatic Test Pattern Generation | 自动测试向量生成 | ATPG；自動測試圖樣產生（台） | 用工具算出能找出制造缺陷的测试数据 |
| Back to the Front End | 退回前端 | 打回前段（台，行话） | 问题大到要回头改 RTL |
| Bandgap Reference | 带隙基准 | BGR；能隙參考電路（台） | 输出几乎不随温度和电源电压变化的基准电压的电路 |
| Blocking Assignment | 阻塞赋值 | 阻隔式指定（台） | Verilog 的 `=`，同一个块的下一行马上看到新值 |
| Bond Pad | 焊盘 | Pad；焊墊（台） | 芯片上与封装连接的金属触点 |
| Bring-up | 点亮 | — | 芯片第一次回来时，依次通电并确认基本功能 |
| Buffer | 缓冲器 | — | 增强信号驱动能力或增加延迟的单元 |
| Built-In Self-Repair | 内建自修复 | BISR | 芯片根据自测试结果，自动用冗余单元替换坏掉的存储单元 |
| Built-In Self-Test | 内建自测试 | BIST；內建自我測試（台） | 在芯片内产生测试激励并检查结果，减少对外部测试机的依赖 |
| Bus | 总线 | 匯流排（台） | 多个模块共用的一组数据、地址与控制信号，以及它们的通信规则 |
| Carry | 进位 | — | 加法中传给下一位的值 |
| Characterization | 特性分析 | — | 改变电压、频率和温度，测出芯片能正常工作的范围 |
| Chemical Mechanical Polishing | 化学机械抛光 | CMP；化學機械研磨（台） | 用化学反应配合机械研磨，把晶圆表面磨平的工艺 |
| Chip Scale Package | 芯片级封装 | CSP；晶片尺寸封裝（台） | 封装面积只比裸片略大（一般不超过 1.2 倍）的小型封装 |
| Chisel | Chisel 语言 | — | 嵌入在 Scala 里的硬件构造语言，可以生成 Verilog |
| Circuit Description Language | CDL 网表格式 | CDL | 语法接近 SPICE 的晶体管级网表格式，常作为 LVS 的原理图侧输入 |
| Clean | 无违例 | — | 检查完全没有违例，例如“LVS clean” |
| Clock | 时钟 | 時脈（台） | 让触发器一起更新的周期性信号 |
| Clock and Data Recovery | 时钟数据恢复 | CDR；時脈資料回復（台） | 从接收到的串行数据里还原出时钟，并用它采样数据的电路 |
| Clock Domain | 时钟域 | 時脈域（台） | 由同一个时钟驱动的一群触发器 |
| Clock Domain Crossing | 跨时钟域 | CDC；跨時脈域（台） | 信号从一个时钟域传到另一个时钟域；行话“过 CDC”指跨域信号经过同步器处理 |
| Clock Gating | 时钟门控 | 時脈閘控（台） | 关掉闲置模块的时钟以节省动态功耗 |
| Clock Skew | 时钟偏斜 | 時脈偏移（台） | 同一个时钟到达不同触发器的时间差 |
| Clock Tree Synthesis | 时钟树综合 | CTS；時脈樹合成（台） | 用多级缓冲器把时钟送到每一个触发器 |
| Code Coverage | 代码覆盖率 | 程式碼覆蓋率（台） | RTL 的每一行与每个分支是否被执行过 |
| Combinational Logic | 组合逻辑 | — | 输出只由当前输入决定的电路 |
| Complementary Metal-Oxide-Semiconductor | 互补金属氧化物半导体 | CMOS | NMOS 与 PMOS 成对使用的电路技术 |
| Congestion | 拥塞 | 塞爆（行话） | 要通过的导线比可用走线轨道还多的区域 |
| Constrained Random Test | 受约束的随机测试 | 受約束的亂數測試（台） | 限制在合法范围内、并偏向边界值的随机测试 |
| Contact | 接触孔 | 接觸窗（台） | 连接晶体管与第一层金属的金属孔 |
| Control and Status Register | 控制与状态寄存器 | CSR；控制與狀態暫存器（台） | 软件用来配置硬件、读取硬件状态的寄存器 |
| Controlled Collapse Chip Connection | 可控塌陷芯片连接 | C4 | 用焊料凸点把芯片正面朝下直接焊到基板上的倒装连接技术 |
| Convolution | 卷积 | — | 在图像上逐一取一小块区域、和权重做点积的神经网络运算 |
| Core-limited | 内核受限 | 受限於核心面積（台） | 裸片大小由内核电路的面积决定 |
| Corner Case | 边界情况 | — | 很少发生的边界情况 |
| Covered | 已覆盖 | cover 到（行话） | 覆盖率统计中已经测到 |
| Critical Path | 关键路径 | — | 延迟最长、决定最高频率的路径 |
| Crosstalk | 串扰 | 串音（台） | 相邻导线通过电容互相干扰 |
| Customer-Owned Tooling | 客户自有掩模模式 | COT | 设计公司自己完成物理设计、拥有掩模，并直接与晶圆厂和封测厂合作的业务模式 |
| Customer Sample | 客户样品 | CS；Commercial Sample | 规格与量产品基本一致、供客户做最终认证的样品 |
| Cycle-Based Simulation | 基于周期的仿真 | — | 每个时钟周期只计算一次电路状态的仿真方式，速度快，但看不到周期内的延迟 |
| Decap Cell | 去耦电容单元 | — | 填在标准单元空隙里、内部做成电容以稳定局部电源的单元 |
| Decoupling Capacitor | 去耦电容 | 去耦合電容（台） | 放在单元附近、就近提供瞬时电流的电容 |
| Delay-Locked Loop | 延迟锁定环 | DLL；延遲鎖定迴路（台） | 调整延迟线，使输出时钟与参考时钟相位对齐的电路 |
| Design for Manufacturability | 可制造性设计 | DFM | 在设计阶段调整版图，降低制造波动对良率的影响 |
| Design for Test | 可测性设计 | DFT；可測試性設計（台） | 在设计阶段加入让芯片容易被测试的电路 |
| Design Rule | 设计规则 | — | 晶圆厂规定的几何限制，例如最小线宽与最小间距 |
| Design Rule Check | 设计规则检查 | DRC | 确认版图符合设计规则 |
| Design Technology Co-Optimization | 设计工艺协同优化 | DTCO | 工艺开发与单元、版图设计同时调整，一起改善 PPA 与成本的做法 |
| Design Under Test | 待测设计 | DUT | 被测试平台测试的设计 |
| Die | 裸片 | 晶粒（台） | 晶圆上一个个相同的电路单元 |
| Digital-to-Analog Converter | 数模转换器 | DAC；數位類比轉換器（台） | 把数字值转换成对应电压或电流的电路 |
| Directed Test | 定向测试 | — | 由工程师挑选特定输入的测试 |
| Dot Product | 点积 | — | 两串数字逐项相乘再求和，是神经网络的主要运算 |
| Double Data Rate | 双倍数据速率 | DDR；雙倍資料率（台） | 在时钟的上升沿和下降沿都传输数据的方式，常指采用它的 DRAM 接口 |
| Dual In-line Package | 双列直插封装 | DIP | 两侧各有一排引脚、可以插入电路板通孔的封装 |
| Dummy Fill | 虚拟填充 | 假圖形（台） | 为了让 CMP 磨得均匀而补上的不通电金属图形 |
| Dump Waves | 导出波形 | dump 波形（行话） | 把仿真的波形存下来用于调试 |
| Dynamic IR Drop | 动态 IR 压降 | — | 大量单元同时翻转时，电源电压瞬间下降 |
| Dynamic Power | 动态功耗 | — | 信号翻转时对电容充放电所消耗的功率 |
| Dynamic Random-Access Memory | 动态随机存取存储器 | DRAM；動態隨機存取記憶體（台） | 用电容存储电荷来记录数据的存储器，密度高，但需要定期刷新 |
| ECO Cell | ECO 单元 | ECO 元件（台） | 平常是填充单元，只改金属层就能变成逻辑门的单元 |
| Electrical Rule Check | 电气规则检查 | ERC | 检查版图或电路里的电气连接错误，例如悬空的栅极和接错的阱电位 |
| Electromigration | 电迁移 | EM | 电流长期推动金属原子，造成导线断裂 |
| Electronic Design Automation | 电子设计自动化 | EDA | 设计芯片用的软件工具 |
| Electrostatic Discharge | 静电放电 | ESD | 带电的人或物体接触芯片时的瞬间放电，可能击穿栅氧化层，因此 I/O 附近需要放置保护电路 |
| Emulator | 硬件仿真器 | — | 把设计映射到专用硬件上运行的验证设备，速度比软件仿真快得多 |
| Engineering Change Order | 工程变更指令 | ECO；工程變更命令（台） | 直接在网表或版图上做的小幅修改 |
| Engineering Sample | 工程样品 | ES | 供内部或早期客户评估功能的样品，特性和规格还可能改变 |
| Equivalence Checking | 等价性检查 | — | 用形式化方法证明两个版本的电路功能相同 |
| Errata | 勘误表 | — | 芯片已知问题与规避方法的清单 |
| Event-Driven Simulation | 事件驱动仿真 | — | 信号变化时才重新计算受影响电路的仿真方式，多数 RTL 仿真器采用 |
| Fabless | 无晶圆厂设计公司 | IC 設計公司（台） | 设计芯片、但没有自己工厂的公司 |
| Fail | 测试失败 | 挂了（行话） | 某个测试没有通过 |
| FastSPICE | 快速 SPICE 仿真 | — | 简化器件模型并分割电路求解，牺牲部分精度换取速度的晶体管级仿真 |
| Fault Coverage | 故障覆盖率 | 故障涵蓋率（台） | 假设的故障中，能被测试向量检测到的比例 |
| Fault Model | 故障模型 | — | 把制造缺陷简化成可以分析的假设 |
| Field-Programmable Gate Array | 现场可编程门阵列 | FPGA；現場可程式化邏輯閘陣列（台） | 内部逻辑可以重新配置的芯片 |
| Filler Cell | 填充单元 | 填充元件（台） | 补在单元行的空隙、让结构保持连续的单元 |
| Fin Field-Effect Transistor | 鳍式场效应晶体管 | FinFET；鰭式場效電晶體（台） | 沟道做成直立的鳍片、栅极从三面包住沟道的晶体管，漏电比平面结构小 |
| Finite State Machine | 有限状态机 | FSM | 根据当前状态与输入决定下一个状态的电路 |
| Flip-Flop | 触发器 | flop；正反器（台） | 在时钟边沿读入输入并保持住的 1 位存储单元 |
| Floorplan | 布图规划 | 平面規劃（台） | 决定裸片大小、大模块位置与电源结构的步骤 |
| Formal Verification | 形式验证 | — | 用数学方法证明某个性质对所有输入都成立 |
| Foundry | 晶圆代工 | — | 替客户制造芯片的商业模式 |
| FPGA Prototyping | FPGA 原型验证 | — | 流片前先把设计放进 FPGA，以较高的运行速度验证功能并开发软件 |
| Freeze | 冻结 | — | 冻结之后不能随意修改，例如 RTL freeze |
| Front End / Back End | 前端／后端 | 前段／後段（台） | IC 设计里指逻辑设计与验证／物理设计 |
| Front End of Line | 前道工艺 | FEOL；前段製程（台） | 在晶圆上制作晶体管的工艺阶段；之后制作金属互连的阶段称为后道工艺（BEOL） |
| Full Adder | 全加器 | — | 把两个位和一个进位相加的电路 |
| Full Custom Design | 全定制设计 | — | 由工程师逐个设计晶体管尺寸和版图的方法，常用于模拟电路和存储单元 |
| Full Respin | 全层重新流片 | — | 从底层开始重做所有掩模 |
| Functional Coverage | 功能覆盖率 | — | 规格里的功能与边界情况是否被测到 |
| Gate-All-Around | 全环绕栅极晶体管 | GAA；環繞閘極電晶體（台） | 栅极从四面包住沟道的晶体管，在更先进的工艺里接替 FinFET |
| Gate Array | 门阵列 | GA；閘陣列（台） | 预先做好晶体管阵列，只定制金属层来实现功能的芯片 |
| Gate Count | 门数 | 邏輯閘數（台） | 以 NAND2 等效数量表示的电路大小 |
| GDSII | GDSII 版图格式 | GDS | 记录集成电路版图的标准文件格式 |
| General-Purpose Input/Output | 通用输入输出 | GPIO | 可以由软件设置方向和电平的通用引脚 |
| Half Adder | 半加器 | — | 把两个位相加、输出和与进位的电路 |
| Handshake | 握手 | 交握（台） | 先固定数据，再用一个同步过的控制信号通知对方读取的跨时钟域做法 |
| Hard IP | 硬核 IP | — | 以完成的版图交付、绑定特定工艺的 IP |
| Hardware Description Language | 硬件描述语言 | HDL | 用来描述电路的语言，例如 Verilog |
| Hierarchy | 层次结构 | 階層（台） | 模块一层包一层的结构 |
| High-Level Synthesis | 高层次综合 | HLS；高階合成（台） | 把 C/C++ 等语言写的算法自动转换成 RTL |
| Hold Buffer | 保持时间缓冲器 | 补 hold buffer（行话） | 为了修复 hold 违例而插入的延迟缓冲器 |
| Hold Time | 保持时间 | hold | 时钟边沿之后，数据必须保持不变的时间 |
| I/O Buffer Information Specification | IBIS 模型 | IBIS | 用电压电流曲线等数据描述 I/O 缓冲器行为的模型格式，用于板级信号完整性仿真 |
| I/O Cell | I/O 单元 | I/O 元件（台） | 负责芯片内外信号传递与静电保护的单元 |
| Infer a Latch | 意外推断出锁存器 | 長出 latch（台，行话） | 综合时意外产生锁存器，例如 `case` 没写 `default` |
| Inrush Current | 浪涌电流 | 湧入電流（台） | 电源开关打开的瞬间，对放完电的电容充电所产生的大电流 |
| Insertion Delay | 插入延迟 | — | 时钟从源头走到触发器的时间 |
| Instance | 实例 | — | 依照模块放进电路里的一份实体 |
| Instantiate | 例化 | — | 放置一个模块的实例 |
| INT8 | 8 位有符号整数 | — | 8 位有符号整数，能表示 -128 到 127 |
| Integrated Circuit | 集成电路 | IC；積體電路（台） | 在一片半导体上做出的大量晶体管与导线 |
| Integrated Clock Gating Cell | 集成时钟门控单元 | ICG；整合式時脈閘控元件（台） | 单元库里不会产生毛刺的时钟门控单元 |
| Inter-IC Sound | I2S 接口 | I2S | 用来传输数字音频的串行接口 |
| Inter-Integrated Circuit | I2C 接口 | I2C；IIC | 用数据和时钟两条线连接多个器件的低速串行总线 |
| Inverter | 反相器 | — | 把 0 变成 1、1 变成 0 的最简单逻辑门 |
| IR Drop | IR 压降 | — | 电流流过电源导线的电阻造成的电压下降 |
| Isolation Cell | 隔离单元 | 隔離元件（台） | 把断电模块的输出固定成已知值的单元 |
| Jitter | 时钟抖动 | Clock Jitter；時脈抖動（台） | 同一个地点时钟每一拍之间的时间变化 |
| Joint Test Action Group | JTAG 接口 | JTAG | 测试与调试用的标准接口（IEEE 1149.1） |
| Known Good Die | 已知良好裸片 | KGD | 封装前已经通过测试、确认可以正常工作的裸片 |
| Latch | 锁存器 | 閂鎖器（台） | 时钟在某个电平期间让数据通过的存储单元 |
| Latch-up | 闩锁效应 | — | CMOS 内部的寄生晶闸管被触发，使电源与地之间持续流过大电流的现象，严重时会烧毁芯片 |
| Latency | 延迟（周期数） | 延遲（拍數）（台） | 从数据进入到结果出来所需的时钟周期数 |
| Layout | 版图 | 佈局（台） | 芯片每一层实际的几何图形 |
| Layout Versus Schematic | 版图与原理图一致性检查 | LVS；佈局與電路圖比對（台） | 确认版图里的电路和网表一致 |
| Leakage Power | 漏电功耗 | — | 晶体管关不紧所消耗的功率 |
| LEF / DEF | LEF／DEF 文件格式 | — | 描述单元外框与引脚位置／布局与布线结果的文件格式 |
| Level Shifter | 电平转换器 | 準位轉換器（台） | 在不同电压的电源域之间转换信号电平的单元 |
| Liberty | Liberty 时序库格式 | LIB | 描述标准单元时序、功耗与面积的文件格式 |
| Lint | 静态代码检查 | — | 不用仿真就能检查 RTL 写法问题的静态工具 |
| Logic Depth | 逻辑深度 | — | 路径上经过的逻辑门级数 |
| Logic Gate | 逻辑门 | 邏輯閘（台） | 按固定规则输出 0 或 1 的基本电路 |
| Logic Synthesis | 逻辑综合 | 邏輯合成（台） | 把 RTL 转成由标准单元组成的网表 |
| Low-Dropout Regulator | 低压差线性稳压器 | LDO；低壓降線性穩壓器（台） | 输入只需略高于输出就能稳压的线性电源电路 |
| Low-Power Design | 低功耗设计 | — | 用时钟门控、电源门控、多电压等手段降低功耗的设计方法 |
| Low-Voltage Differential Signaling | 低压差分信号 | LVDS；低電壓差動訊號（台） | 用一对导线上的小幅电压差传输数据的高速接口标准 |
| Macro | 宏单元 | 巨集（台） | 形状固定的大模块，例如 SRAM 与 PLL |
| March Test | March 算法 | March 演算法（台） | 依次走过每个地址读写的存储器测试方法 |
| Mask Data Preparation | 掩模数据准备 | 光罩資料準備（台） | 流片后把 GDS 转成掩模用的数据，包括 OPC |
| Mask / Reticle | 光掩模 | 光罩（台） | 带有一层电路图形的石英板 |
| Mass Production | 量产 | MP | 产品通过认证后，按正式流程大批量生产 |
| Master / Slave | 主设备／从设备 | Manager / Subordinate（AMBA 新用语） | 总线上主动发起传输的一方／响应传输的一方 |
| Mature Node | 成熟工艺节点 | 成熟製程（台） | 已量产多年、成本较低的工艺世代 |
| Mean Time Between Failures | 平均故障间隔时间 | MTBF | 平均多久失效一次，用来评估同步器 |
| MEBES | MEBES 掩模格式 | — | 供电子束掩模写入设备使用的图形数据格式 |
| Memory Built-In Self-Test | 存储器内建自测试 | MBIST；記憶體內建自我測試（台） | 在芯片内测试 SRAM 的控制电路 |
| Memory Compiler | 存储器编译器 | 記憶體編譯器（台） | 按需求生成 SRAM 模块的工具 |
| Metal Fix | 金属层修正 | — | 只改金属层的修正 |
| Metastability | 亚稳态 | meta（行话） | 触发器的输出暂时停在 0 与 1 之间的状态 |
| MIM / MOM Capacitor | MIM／MOM 电容 | — | 在两层金属板之间夹薄介质做成的电容／利用相邻金属线侧壁做成的电容 |
| Mode | 模式 | — | 芯片的运行状态，例如正常运算或扫描移位 |
| Module | 模块 | 模組（台） | Verilog 描述电路的基本单位 |
| Multi-Chip Module | 多芯片模组 | MCM | 把多颗裸片装在同一块基板上、封装成一个器件 |
| Multi-Corner Multi-Mode | 多工艺角多模式分析 | MCMM；多模式多角落分析（台） | 在所有模式与工艺角的组合下分析时序 |
| Multi-Project Wafer | 多项目晶圆 | MPW；多專案晶圓（台） | 多个设计共用掩模与晶圆流片，分摊费用 |
| Multiplexer | 多路选择器 | MUX；多工器（台） | 根据选择信号让其中一个输入通过的电路 |
| Multiplier | 乘法器 | — | 计算两数乘积的组合逻辑 |
| Multiply-Accumulate Unit | 乘累加单元 | MAC；乘加單元（台） | 两数相乘后加进累加器的单元 |
| NAND2 Equivalent | NAND2 等效门数 | NAND2 等效閘數（台） | 以两输入 NAND 的面积为单位表示的电路大小 |
| Netlist | 网表 | — | 单元与单元之间连线的清单 |
| Network on Chip | 片上网络 | NoC | 用路由器和数据包连接芯片内各模块的互连方式，适合模块很多的 SoC |
| Neural Processing Unit | 神经网络处理器 | NPU | 专门执行神经网络运算的芯片或模块 |
| NMOS / PMOS | NMOS／PMOS 晶体管 | — | 栅极为 1 时导通／栅极为 0 时导通的晶体管 |
| Non-blocking Assignment | 非阻塞赋值 | 非阻隔式指定（台） | Verilog 的 `<=`，所有更新在同一个时间点一起生效 |
| Non-Recurring Engineering | 一次性工程费用 | NRE | 开发一颗芯片时只发生一次的费用，例如设计、掩模与测试开发 |
| OASIS | OASIS 版图格式 | — | 比 GDSII 更精简的版图文件格式 |
| On-Chip Variation | 片上偏差 | OCV；晶片上變異（台） | 同一颗芯片上不同位置的器件特性差异 |
| One-Time Programmable Memory | 一次性可编程存储器 | OTP | 只能写入一次、断电后仍保留内容的存储器，常用来存放校准值、密钥或芯片编号 |
| Optical Proximity Correction | 光学邻近效应修正 | OPC；光學鄰近效應修正（台） | 修改掩模图形，补偿曝光时的变形 |
| Optimized Away | 被优化掉 | 被 optimize 掉（行话） | 被综合工具删掉，例如输出没有连接的寄存器 |
| Outsourced Semiconductor Assembly and Test | 封装测试厂 | OSAT | 提供封装与测试服务的公司 |
| Overflow | 溢出 | 溢位（台） | 运算结果超出位宽能表示的范围 |
| Package | 封装 | — | 保护裸片，并把焊盘连接到电路板的外壳与基板 |
| Pad-limited | 焊盘受限 | 受限於焊墊（台） | 裸片大小由焊盘的数量决定 |
| Parasitic Extraction | 寄生参数提取 | LPE；抽 RC（行话）；寄生萃取（台） | 从版图算出每条导线的电阻与电容 |
| Partial Product | 部分积 | — | 乘法中，乘数的一个位乘上被乘数的结果 |
| Peak Performance | 峰值算力 | 峰值運算量（台） | 所有运算单元都在工作时的理论最高性能 |
| Performance, Power, Area | 性能、功耗、面积 | PPA；效能、功耗、面積（台） | 评估设计的三个基本指标 |
| Periodic Steady-State Analysis | 周期稳态分析 | PSS | 直接求出电路周期性稳定波形的仿真方法，常用于振荡器和混频器 |
| Peripheral Component Interconnect Express | PCIe 接口 | PCIe | 以差分串行通道连接处理器与显卡、固态硬盘等设备的高速接口 |
| Phase-Locked Loop | 锁相环 | PLL；鎖相迴路（台） | 把参考时钟倍频成芯片内部时钟的模拟电路 |
| Physical Design | 物理设计 | 實體設計（台） | 把网表变成版图的过程，包括布图规划、布局、时钟树综合与布线 |
| Physical Verification | 物理验证 | 實體驗證（台） | 流片前对版图做的检查，主要包括 DRC、LVS 与 ERC |
| Pipeline | 流水线 | 管線（台） | 用触发器把一段长运算切成好几段；行话“切一刀”指插入一级流水线 |
| Placement | 布局 | 擺置（台） | 决定每一个标准单元位置的步骤 |
| Placement and Routing | 布局布线 | PnR；P&R；APR；擺置與繞線（台） | 决定单元位置并用金属导线把它们连接起来的步骤 |
| Post-Silicon Validation | 硅后验证 | 矽後驗證（台） | 芯片回来后，在真正的芯片上做的验证 |
| Power Delivery Network | 供电网络 | PDN | 从稳压器经电路板、封装到芯片内部晶体管的整条供电路径 |
| Power Domain | 电源域 | — | 可以独立开关电源的区域 |
| Power Gating | 电源门控 | 電源閘控（台） | 切断闲置模块的电源以节省漏电 |
| Power Grid | 电源网络 | — | 把电源送到每一个单元的导线网络 |
| Power Integrity | 电源完整性 | PI | 供电电压在负载变化时仍保持在允许范围内的程度 |
| Power Ring / Power Stripe | 电源环／电源条 | — | 环绕内核的粗电源线／上层金属平行的电源线 |
| Process Corner | 工艺角 | PVT corner；製程角落（台） | 工艺、电压、温度极端值组合出的分析条件 |
| Process Design Kit | 工艺设计套件 | PDK；製程設計套件（台） | 晶圆厂提供给设计者的设计规则与电学模型 |
| Process Simulation | 工艺仿真 | 製程模擬（台） | 用软件计算离子注入、扩散、刻蚀等步骤之后的器件结构 |
| Quad Flat No-lead Package | 方形扁平无引脚封装 | QFN | 用底部四周的金属触点代替外伸引脚的扁平封装 |
| Quad Flat Package | 方形扁平封装 | QFP | 四边都有外伸引脚的扁平封装 |
| Quad Serial Peripheral Interface | 四线 SPI 接口 | QSPI | 把 SPI 的数据线增加到四条以提高速度，常用来连接外部 Flash |
| Quantization | 量化 | — | 把浮点数换成位数较少的整数来计算 |
| Random Seed | 随机种子 | seed；亂數種子（台） | 决定随机测试输入的初始值，用来复现测试 |
| Read-Only Memory | 只读存储器 | ROM；唯讀記憶體（台） | 正常工作时只能读取、断电后仍保留内容的存储器，常用来存放启动代码 |
| Redistribution Layer | 重布线层 | RDL | 把焊盘引到其他位置的附加金属层，用于倒装芯片和先进封装 |
| Redundancy Repair | 冗余修复 | 修補（台） | 用备用的存储单元取代坏掉的存储单元 |
| Reference Model | 参考模型 | golden；golden model | 按照规格算出正确答案的软件模型 |
| Register | 寄存器 | 暫存器（台） | 由多个触发器组成、存放多位数据的单元 |
| Register Map | 寄存器映射表 | 暫存器對照表（台） | 列出每个寄存器的地址、名称与用途，固件据此编写驱动程序 |
| Register Transfer Level | 寄存器传输级 | RTL；暫存器傳輸層級（台） | 以寄存器之间的数据搬移来描述电路的抽象层级 |
| Regression Test | 回归测试 | regression | 定期重跑所有测试，确认修改没有弄坏原有功能 |
| Reset | 复位 | 重置（台） | 让电路回到已知初始状态的信号 |
| Reset Domain Crossing | 跨复位域 | RDC；跨重置域（台） | 信号从一个复位域传到另一个复位域；两边的异步复位不同时生效时，可能造成亚稳态 |
| Reset Synchronizer | 复位同步器 | 重置同步器（台） | 让复位的解除对齐时钟边沿的电路 |
| Ripple Carry Adder | 行波进位加法器 | 漣波進位加法器（台） | 进位一位一位往上传的加法器 |
| RISC-V | RISC-V 指令集架构 | — | 开放、可免费使用的精简指令集架构 |
| Routing | 布线 | 繞線（台） | 用金属导线连接单元的步骤 |
| Samples Are Back | 样片回片 | 樣品回來了（台，行话） | 第一批芯片送回实验室 |
| Saturation | 饱和 | — | 溢出时停在最大值或最小值 |
| Scan Chain | 扫描链 | — | 测试模式下串接成移位寄存器的触发器 |
| Scan Compression | 扫描压缩 | — | 用少数引脚驱动大量扫描链的电路 |
| Scan Flip-Flop | 扫描触发器 | 掃描正反器（台） | 前面多了一个多路选择器、可以串进扫描链的触发器 |
| Scribe Line | 划片道 | 切割道（台） | 裸片之间留给切割与测试结构的区域 |
| SDC | SDC 时序约束格式 | — | 常用的时序约束文件格式 |
| Seal Ring | 密封环 | Edge Seal | 沿着裸片边缘、防止裂纹与湿气进入电路的金属墙 |
| Sequential Logic | 时序逻辑 | 循序邏輯（台） | 含有存储单元、输出也和过去状态有关的电路 |
| Serial Peripheral Interface | SPI 接口 | SPI | 用时钟、片选和两条数据线连接外设的同步串行接口 |
| Serializer/Deserializer | 串行器／解串器 | SerDes | 把并行数据转成高速串行数据发送，并在接收端还原的电路 |
| Setup Time | 建立时间 | setup | 时钟边沿之前，数据必须稳定的时间 |
| Shielding | 屏蔽 | — | 在敏感导线旁放接地线以减少串扰 |
| Shmoo Plot | Shmoo 图 | shmoo | 以电压和频率为两轴，标出芯片能否正常工作的图 |
| Shuttle | MPW 班次 | — | 多项目晶圆（MPW）的一次流片班次 |
| Sign Extension | 符号扩展 | 符號延伸（台） | 有符号数加宽时，把最高位复制到新的位 |
| Signal Integrity | 信号完整性 | SI | 信号在串扰与噪声下仍保持正确的程度 |
| Signed / Unsigned | 有符号数／无符号数 | 有號數／無號數（台） | 能不能表示负数的两种位解读方式 |
| Signoff | 签核 | — | 流片前逐项确认并由负责人正式核准；也指某一项检查正式通过 |
| Silicon Intellectual Property | 硅知识产权 | IP；矽智財（台） | 可以授权放进芯片里的电路模块 |
| Simulation | 仿真 | 模擬（台） | 用软件计算电路在给定输入下的行为 |
| Simulation Program with Integrated Circuit Emphasis | SPICE 仿真程序 | SPICE | 求解晶体管级电路的电压与电流，精度高但速度慢的仿真程序 |
| Simultaneous Switching Output / Noise | 同时开关输出／噪声 | SSO；SSN | 多个 I/O 同时翻转的情形／由此在电源和地上引起的噪声 |
| SKILL | SKILL 语言 | — | Cadence 工具使用的脚本语言，源自 Lisp |
| Slack | 时序裕量 | 時序餘裕（台） | 最晚必须到达的时间减去实际到达的时间；行话“slack 爆了”指 slack 为负且差很多 |
| Smoke Test | 冒烟测试 | — | 最基本、跑得最快的测试，确认没有大问题 |
| Soft IP | 软核 IP | — | 以 RTL 等可综合形式交付、可以移植到不同工艺的 IP |
| Spare Cell | 备用单元 | 備用元件（台） | 预先撒在版图里、供之后修改使用的单元 |
| Specification | 规格书 | spec | 描述芯片功能、性能、接口与限制的文档 |
| SPEF | SPEF 寄生参数格式 | — | 记录寄生电阻与电容的文件格式 |
| Standard Cell | 标准单元 | 標準元件（台） | 预先设计好、高度统一、可以并排摆放的逻辑门或触发器 |
| Standard Cell Library | 标准单元库 | 標準元件庫（台） | 高度一致、特性已测好的逻辑门与触发器集合 |
| Standard Delay Format | SDF 延迟格式 | SDF | 记录单元与连线延迟的文件格式，用于带时序的门级仿真 |
| Static Random-Access Memory | 静态随机存取存储器 | SRAM；靜態隨機存取記憶體（台） | 芯片上常用的存储器，每个位通常用 6 个晶体管 |
| Static Timing Analysis | 静态时序分析 | STA | 不需要输入激励，检查每一条路径时序的方法 |
| Stepping | 芯片版本 | A0、A1、B0 等版本代号 | 修正设计后的芯片版本代号，例如 A0、A1 |
| Stuck-at Fault | 固定型故障 | — | 假设某个信号固定在 0 或 1 的故障模型 |
| Synchronizer | 同步器 | — | 让跨时钟域的信号安全进入新时钟域的电路 |
| System on Chip | 片上系统 | SoC；系統單晶片（台） | 把处理器、存储器、接口等整合在一起的单颗芯片 |
| SystemC | SystemC 语言 | — | 以 C++ 类库形式提供的系统级建模与仿真语言（IEEE 1666） |
| Tap Cell | 阱接触单元 | — | 只含阱接触和衬底接触、没有逻辑功能的单元；很多单元库的标准单元自身不带这些接触，需要按设计规则另外插入 |
| Tape-out | 流片 | TO；下線（台） | 把签核完成的设计正式交给晶圆厂 |
| Technology Computer-Aided Design | 半导体工艺与器件仿真 | TCAD | 用物理模型计算半导体工艺结果和器件特性的软件与方法 |
| Technology Node | 工艺节点 | 製程節點（台） | 工艺世代的名称，例如 28 nm；先进工艺里的数字已不等于实际线宽 |
| Temperature Inversion | 温度反转 | — | 低温时电路反而变慢的现象 |
| Test Key | 测试键 | — | 晶圆厂放在划片道上、用来确认工艺结果的测试结构 |
| Testbench | 测试平台 | TB | 送入输入并检查输出的验证程序 |
| Threshold Voltage | 阈值电压 | Vt；臨界電壓（台） | 让晶体管导通所需的最低栅极电压 |
| Throughput | 吞吐量 | — | 每个时钟周期能完成的工作量 |
| Timing Closure | 时序收敛 | 收 timing（行话） | 反复修正，直到没有时序违例 |
| Timing Constraints | 时序约束 | 時序限制（台） | 描述时钟与输入输出时序要求的设置 |
| Toggle Rate | 翻转率 | 切換率（台） | 信号翻转的频繁程度，用来估算功耗 |
| Tool Command Language | Tcl 语言 | Tcl | EDA 工具普遍支持的脚本语言 |
| Total Negative Slack | 总负时序裕量 | TNS；總負 slack（台） | 所有违例路径的负 slack 总和 |
| Transition Fault | 跳变故障 | 轉態故障（台） | 信号在一个时钟周期内来不及改变的故障模型 |
| Truth Table | 真值表 | — | 列出所有输入组合与输出的表 |
| Turnkey Service | 一站式服务 | 交钥匙服务 | 由一家供应商代为处理流片、封装、测试与交货的服务 |
| Two's Complement | 补码 | 二補數（台） | 数字电路最常用的负数表示法 |
| Unified Power Format | 统一功耗格式 | UPF | 描述电源域与低功耗设计意图的标准格式（IEEE 1801） |
| Universal Asynchronous Receiver/Transmitter | 通用异步收发器 | UART | 不需要共用时钟、靠双方约定波特率来传输的串行接口 |
| Universal Chiplet Interconnect Express | UCIe 接口 | UCIe | 连接同一封装内各芯粒（chiplet）的开放互连标准 |
| Universal Serial Bus | 通用串行总线 | USB | 连接计算机与外设的通用接口标准 |
| Universal Verification Methodology | 通用验证方法学 | UVM | 业界标准的验证方法学（IEEE 1800.2） |
| Useful Skew | 有用偏斜 | 有用偏移（台） | 刻意安排、让慢路径借时间的时钟偏斜 |
| Utilization | 利用率 | 使用率（台） | 标准单元占内核可摆放面积的比例 |
| Verification | 验证 | — | 证明设计按规格工作的工作 |
| Verification Plan | 验证计划 | — | 从规格逐条写出的验证项目清单 |
| Verilog-AMS | Verilog-AMS 语言 | — | 在 Verilog 基础上加入模拟信号描述的混合信号建模语言 |
| Verilog / SystemVerilog | Verilog／SystemVerilog 语言 | — | 最常用的硬件描述语言（IEEE 1364／IEEE 1800） |
| Very-Large-Scale Integration | 超大规模集成电路 | VLSI；超大型積體電路（台） | 在一颗芯片上集成大量晶体管的技术，也泛指这类芯片的设计 |
| VHSIC Hardware Description Language | VHDL 语言 | VHDL | 与 Verilog 并列的常用硬件描述语言（IEEE 1076） |
| Via | 通孔 | 導通孔（台） | 连接上下两层金属的金属孔 |
| Violation | 违例 | 違規（台） | 检查中不符合要求的项目，例如 setup 违例 |
| Virtual Prototype | 虚拟原型 | — | 用软件模型模拟整颗芯片，让软件团队在芯片完成前就能开始开发 |
| Wafer | 晶圆 | — | 用来制造芯片的圆形半导体薄片，一片上可以做出许多裸片 |
| Wafer Fabrication | 晶圆制造 | — | 在晶圆上反复进行沉积、光刻、刻蚀等步骤，做出电路的过程 |
| Wafer Inspection | 晶圆检测 | — | 制造过程中检查晶圆表面缺陷与图形异常的步骤 |
| Wafer-Level Packaging | 晶圆级封装 | WLP | 在晶圆切割之前就完成大部分封装步骤的技术 |
| Waiver | 豁免 | waive | 经过分析与核准、刻意不修正的违例 |
| Waveform | 波形 | — | 仿真时信号随时间变化的记录，常存成 VCD 文件 |
| Weight | 权重 | — | 神经网络训练出来、和激活值相乘的参数 |
| Wishbone | Wishbone 总线 | — | 开源硬件社区常用的片上总线规范 |
| Work in Process | 在制品 | WIP | 已经投入生产线、还没有完成的晶圆 |
| Workaround | 规避方案 | 繞過（台） | 用固件或软件避开硬件的错误 |
| Worst Negative Slack | 最差负时序裕量 | WNS；最差負 slack（台） | 所有路径中最差的 slack |
| Wrap-around | 回绕 | 繞回（台） | 溢出时从最大值直接跳到最小值 |
| Yield | 良率 | — | 合格裸片占全部裸片的比例 |
