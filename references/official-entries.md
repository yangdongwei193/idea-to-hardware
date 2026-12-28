# 乐鑫、兆易创新、嘉立创、Xometry、拓竹核实过的官网入口与公开能力

> 核对时间：2026-12-27（北京时间），从各家官网公开页面读取。页面地址、产品线、工艺与材料清单都可能调整，以官网实时页面为准。
> 本技能为第三方独立工具，与乐鑫、兆易创新、嘉立创、Xometry 择幂科技、拓竹均无官方关联。

## 1. 乐鑫 Espressif（主控）

| 用途 | 入口 | 说明 |
| --- | --- | --- |
| 芯片列表 | https://www.espressif.com/zh-hans/products/socs | 页面列出 ESP32、ESP32-S2/S3/S31、ESP32-C2/C3/C5/C6/C61、ESP32-P4、ESP32-H2/H21/H4、ESP32-E22、ESP8266 等系列 |
| 模组列表 | https://www.espressif.com/zh-hans/products/modules | 各系列模组，如 ESP32-S3-WROOM-1、ESP32-C3-MINI-1 等 |
| 开发板列表 | https://www.espressif.com/zh-hans/products/devkits | 官方开发板 |
| 硬件选型指南 | https://docs.espressif.com/projects/esp-techpedia/zh_CN/latest/esp-friends/get-started/board-selection.html | 乐鑫 ESP-Techpedia「硬件选型」，含芯片对比表、芯片/模组/开发板区别 |
| 技术文档 | https://www.espressif.com/zh-hans/support/documents/technical-documents | 数据手册、技术参考手册、硬件设计指南 |
| ESP-IDF 编程指南 | https://docs.espressif.com/projects/esp-idf/en/latest/esp32/ | 官方开发框架文档 |

**芯片 / 模组 / 开发板的区别（ESP-Techpedia 硬件选型页原文要点）：**
- 芯片不能直接上电使用，需要晶振、Flash、天线等基础外部电路；用芯片自行设计产品需要自行通过无线通信协议的认证，会增加成本和时间。
- 模组集成了芯片、晶振电路、天线电路、Flash 和 PSRAM 存储；乐鑫模组通常具备 FCC、CE 等认证，开发者不必自己做天线匹配和射频认证细节。（注意：模组认证不等于整机合规。）
- 开发板在芯片或模组基础上集成了供电电路、下载电路，可直接用于开发调试；项目初期常用开发板验证，量产阶段再集成模组。

**选型页给出的资源建议：**
- GPIO 数量：UART、I2C、SPI 每种接口需 2–4 个 GPIO；LED、按键、继电器等控制信号每个需 1 个 GPIO。
- RAM / PSRAM：简单应用（如传感器采集）ESP32-C 系列内部 RAM 足够；涉及摄像头、LVGL 图形界面等大型应用，优先选支持 PSRAM 的芯片。
- Flash：仅存储固件和 OTA 往往 4 MB 即可；含网页或多语言资源建议 8 MB 及以上。

## 1B. 兆易创新 GigaDevice GD32（主控，工控/纯控制方向，v1.3.0）

> 核对时间：2026-12-28（北京时间），以下地址均返回 HTTP 200。

| 用途 | 入口 | 说明 |
| --- | --- | --- |
| 兆易创新官网 | https://www.gigadevice.com.cn/ | 公司官网，产品中心含 32 位微控制器（MCU） |
| 兆易创新 MCU 产品页 | https://www.gigadevice.com.cn/product/mcu/ | 按高性能、主流型、入门级、低功耗、无线 MCU 和模组、车规级、专用 MCU 等分类列出 GD32 系列 |
| GD32 MCU 官网首页 | https://www.gd32mcu.com/cn | GD32 MCU 专属网站 |
| GD32 产品导航 | https://www.gd32mcu.com/cn/product | Arm Cortex-M3 / M4 / M23 / M33 / M7、RISC-V MCU 等 |
| Cortex-M3 产品线 | https://www.gd32mcu.com/cn/product/m3 | GD32F1、GD32F2 系列 |
| Cortex-M4 产品线 | https://www.gd32mcu.com/cn/product/m4 | GD32F3、GD32F4、GD32E103 系列 |
| Cortex-M23 产品线 | https://www.gd32mcu.com/cn/product/m23 | GD32E23x、GD32L23x 系列 |
| Cortex-M33 产品线 | https://www.gd32mcu.com/cn/product/m33 | GD32E5 系列、GD32W515 等 |
| Cortex-M7 产品线 | https://www.gd32mcu.com/cn/product/m7 | GD32H7 系列 |
| RISC-V 产品线 | https://www.gd32mcu.com/cn/product/risc | GD32VF103、GD32VW553 |
| 资料下载 | https://www.gd32mcu.com/cn/download | 数据手册、用户手册、应用笔记（含各系列硬件开发指南）、勘误手册、固件库、烧录工具等 |
| 官方工具 | https://www.gd32mcu.com/cn/ecosystem/officialTools | GD32 官方开发与烧录工具 |

注意：`https://www.gd32mcu.com/cn/product/riscv` 返回 404，RISC-V 页面的正确地址是 `/cn/product/risc`。

## 2. 嘉立创 JLC（PCB + SMT）

以下入口沿用原嘉立创单品技能中 2026-12-19 核对过的结果：

| 用途 | 入口 |
| --- | --- |
| 嘉立创官网首页 | https://www.jlc.com/ |
| PCB 在线计价 / PCB 下单 | https://pcb.jlc.com/newOrder/#/pcb/pcbPlaceOrder |
| 嘉立创 SMT 首页 | https://www.jlc-smt.com/ |
| SMT 在线下单 | https://www.jlc-smt.com/order |
| SMT 贴片元器件库 | https://www.jlc-smt.com/lcsc/index |
| BOM 备料 | https://www.jlc-smt.com/bom |
| 嘉立创客户中心（需登录） | https://member.jlc.com/ |
| 我的 SMT 订单 | https://member.jlc.com/center/smt/home/order/smt_list/ |
| 领券中心 | https://www.jlc.com/coupons |
| 立创商城首页 | https://www.szlcsc.com/ |

页面地址可能调整；打不开时从嘉立创官网首页导航进入。

## 3. Xometry 择幂科技（精密零件加工）

| 用途 | 入口 | 核对情况 |
| --- | --- | --- |
| 中文官网首页 | https://xometry.asia/zh-hans/ | 可访问；页面标题「Xometry择幂科技官网｜一站式按需制造服务商: CNC加工, 3D打印, 注塑成型」 |
| 英文（亚洲站）首页 | https://xometry.asia/en/ | 可访问 |
| 实时报价入口 | https://get.xometry.asia/?locale=zh-hans | 中文首页「获取实时报价」链接；为动态页面 |
| 登录入口 | https://get.xometry.asia/sign_in?locale=zh-hans | 中文首页「登录」链接 |
| CNC 加工 | https://xometry.asia/zh-hans/cnc-machining/ | 可访问 |
| 钣金加工 | https://xometry.asia/zh-hans/sheet-metal/ | 可访问 |
| 注塑成型 | https://xometry.asia/zh-hans/injection-moulding/ | 可访问 |
| 如何获取报价 | https://xometry.asia/zh-hans/how-to-get-a-quote/ | 可访问 |
| 制造材料 | https://xometry.asia/zh-hans/materials/ | 可访问 |
| 美国站（英文） | https://www.xometry.com/ | 本次从检查环境直接访问返回 403，通过网页读取工具可读到页面内容；面向美国等市场，国内用户一般用亚洲站 |

**公开能力（亚洲站首页与工艺页）：**
- 工艺：CNC 加工（车削、铣削、钻孔）、钣金（激光切割、等离子切割、水射流切割、折弯）、3D 打印（SLA、SLS、MJF、FDM、SLM 等）、注塑成型、真空复模、压铸、表面处理等；首页写「支持21+工艺，200+材料」。
- 首页说明实时报价引擎兼容 STEP、Mesh、Parasolid 和 ACIS 文件。
- 钣金页列出可上传格式：STEP | STP | SLDPRT | STL | IPT | 3DXML | CATPART | PTC | PRT | SAT | DXF。
- 注塑页列出：STEP • STP • SLDPRT • IPT • 3DXML • CATPART • PCT • PRT • SAT。
- 美国站首页列出：STEP • STP • SLDPRT • STL • DXF • IPT • X_T • X_B • 3DXML • CATPART • PRT • SAT • 3MF • JT。不同站点、不同工艺可接受的格式可能不同，以上传页面实际提示为准。
- CNC 页：支持一件起做；一次上传可同时接收最多 20 个零部件的报价；提供 DFM 反馈；可提供材料证书、RoHS 证书及 CMM、首件检验等报告。
- 钣金页：提供符合 ISO 2768（标准级、精细级）和 ISO 286（等级 8、7、6）的多种公差选项。
- 「如何获取报价」页：实时报价引擎适用于原型及中小批量，支持 CNC 加工、钣金、3D 打印和真空复模；编辑规格时可选择公差，如有需要可指定螺纹数量和螺孔数量，此时需额外上传一份图纸。
- 下单后由 Xometry 工程师分析检验设计；订单确认与支付由客户在平台完成。

**CNC 材料（CNC 页公开列表，节选）：** 铝合金 5083/6060/6061/6082/7075；钢 S45C、S50C、Q235、40Cr 等；不锈钢 SUS 303/304/316L、17-4PH 等；铜和黄铜 H62 等；钛 TC4 等；聚合物 ABS、PMMA、POM、PA、PC、PEEK、PP、PTFE 等。
**CNC 表面处理（节选）：** 阳极氧化（II 型）、硬质阳极氧化（III 型）、喷粉、电解抛光、钝化、化学镀镍、镀金、镀锌、发黑等。自定义表面处理需工程师手动审核。

## 4. 拓竹 Bambu Lab（3D 打印外壳）

| 用途 | 入口 | 核对情况 |
| --- | --- | --- |
| 拓竹全球站中文首页 | https://www.bambulab.com/zh | 可访问 |
| 拓竹中国站首页 | https://bambulab.cn/zh-cn | 可访问 |
| Bambu Studio 下载 | https://www.bambulab.com/zh/download/studio | 可访问；Windows 10（64 位）及以上、macOS 10.15 及以上，Linux 版在 GitHub |
| 耗材对比指南 | https://www.bambulab.com/zh/filament/guide | 可访问 |
| 官方 Wiki | https://wiki.bambulab.com/zh/home | 可访问；目录含 H3C、H2 系列、X 系列、P 系列、A 系列，以及 AMS 系列 |
| Bambu Studio STEP 格式说明 | https://wiki.bambulab.com/en/software/bambu-studio/step | 可访问 |
| MakerWorld 模型社区 | https://makerworld.com/ | 拓竹官网链接；本次直接访问返回 403，通过网页读取工具可读到页面 |

**公开信息：**
- 官网与 Wiki 出现的打印机系列/型号包括 H2 系列（如 H2D、H2S、H2C）、P 系列（如 P1S、P2S）、X 系列、A 系列（如 A1、A1 mini）、P3C、H3C 等；具体在售型号与参数以官网为准。
- Bambu Studio 是开源切片软件，基于 3MF 项目格式，支持多盘、多色打印（配合 AMS）、远程发送打印任务。
- Bambu Studio 支持直接导入 STEP 文件（基于 OpenCASCADE），导入时自动转成高精度三角网格，可调「linear deflection」「angle deflection」；STEP 还保留装配中各零件的相对位置（装配视图）。当然也支持常见的 STL、3MF。
- 耗材对比指南列出的系列包括 PLA、PETG、ABS/ASA、PC、TPU、PET-CF、PA-CF、PA-GF、PPS-CF、PPA-CF 等，并给出耐热（HDT）、韧性、是否需要打印前干燥等信息。
