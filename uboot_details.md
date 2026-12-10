# 1. uboot SPL 启动流程
board/hobot/common/s600_spl.c: board_init_f
common/spl/spl.c:             board_init_r
                                    |
board/hobot/common/s600_spl.c:      spl_board_init
                                            |
arch/arm/mach-hobot/super/s600_boot_info.c:  hb_spl_set_sci_boot_flags -> hb_fetch_boardinfo()
根据设备树的/board_cfg 节点，获取重要的：
boardid： 根据boardid 匹配对应的/board_cfg 子节点；
hw_name = "rdk";
version = "V0P1"; 
pcie_mode = "rc";  
fdt_feat = "drobot-s600-rdk";
pxe_label = "drobot-s600-rdk-v0p1-kernel"; 
bootsrc 

## 1.1 MULTI_DTB_FIT 机制
MULTI_DTB_FIT 机制允许将多个 Device Tree（DTB）打包成一个 FIT 镜像，并追加到 U-Boot 或 SPL 二进制文件末尾。**FIT 中包含哪些 DTB，分别由 `CONFIG_OF_LIST`（U-Boot 阶段）或 `CONFIG_SPL_OF_LIST`（SPL 阶段）配置决定。** 系统启动时，由对应阶段根据当前硬件平台信息，通过 `board_fit_config_name_match()` 从 FIT 中选择匹配的 DTB。其中，`CONFIG_MULTI_DTB_FIT` 用于 U-Boot 阶段，`CONFIG_SPL_MULTI_DTB_FIT` 用于 SPL 阶段。该机制使同一份启动固件能够支持多个开发板或不同硬件版本。

结合前面分析的 U-Boot Makefile：
```makefile
MKIMAGEFLAGS_fit-dtb.blob = -f auto -A $(ARCH) -T firmware \
    -C none -O u-boot -a 0 -e 0 -E \
    $(patsubst %,-b arch/$(ARCH)/dts/%.dtb,$(subst ",,$(CONFIG_OF_LIST))) \
    -d /dev/null
```
假设 CONFIG_OF_LIST 配置了两个 DTB： CONFIG_OF_LIST="board_a board_b"
那么 FIT 中会包含两个 DTB 数据。逻辑上可以理解为：
FIT
│
├── /                       FIT 根节点
│   ├── description
│   ├── timestamp
│   │
│   ├── images              镜像数据描述
│   │   │
│   │   ├── fdt-board_a     board_a 对应的 DTB
│   │   │   ├── description
│   │   │   ├── type
│   │   │   ├── arch
│   │   │   ├── compression
│   │   │   ├── data-offset
│   │   │   └── data-size
│   │   │
│   │   └── fdt-board_b     board_b 对应的 DTB
│   │       ├── description
│   │       ├── type
│   │       ├── arch
│   │       ├── compression
│   │       ├── data-offset
│   │       └── data-size
│   │
├── /configurations
│   │
│   ├── default = "conf-board-a"
│   │
│   ├── conf-board-a
│   │   ├── description = "board_a"
│   │   └── fdt = "fdt-board-a"
│   │
│   └── conf-board-b
│       ├── description = "board_b"
│       └── fdt = "fdt-board-b"
│
├── 外部数据区
│   ├── board_a.dtb 的二进制数据
│   └── board_b.dtb 的二进制数据
│
└── FIT 结束

所以，uboot 的最终结构是：
                            u-boot.bin
                    +---------------------------+
                    |                           |
                    |       U-Boot 主程序        |
                    |                           |
                    +---------------------------+  uboot 的 _end
                    |                           |
                    |       FIT 描述结构         |
                    |                           |
                    +---------------------------+
                    |       board-a.dtb         |
                    +---------------------------+
                    |       board-b.dtb         |
                    +---------------------------+
                    |       board-c.dtb         |
                    +---------------------------+
                    

## 1.2 SPL 加载设备的基本流程  
u-boot-spl.bin = SPL

```
顶层 Makefile
    |
    | make obj=spl -f scripts/Makefile.spl all
    v
    
include $(srctree)/config.mk
include $(srctree)/arch/$(ARCH)/Makefile


INPUTS-y	+= $(obj)/$(SPL_BIN).bin $(obj)/$(SPL_BIN).sym
all:	$(INPUTS-y)  

arch/arm/Makefile:103:head-y := arch/arm/cpu/$(CPU)/start.o
u-boot-spl-init := $(head-y)
head-y 通常包含 SPL 启动入口对应的目标文件，例如 start.o，而 start.o 通常就是由 start.S 编译生成的。


machine-$(CONFIG_ARCH_HOBOT)            += hobot
machdirs := $(patsubst %,arch/arm/mach-%/,$(machine-y))
arch/arm/Makefile:101:libs-y += $(machdirs)
arch/arm/Makefile:111:libs-y += arch/arm/cpu/$(CPU)/
arch/arm/Makefile:112:libs-y += arch/arm/cpu/
arch/arm/Makefile:113:libs-y += arch/arm/lib/
arch/arm/Makefile:117:libs-y += arch/arm/mach-imx/
arch/arm/Makefile:121:libs-y += arch/arm/mach-imx/
arch/arm/Makefile:126:libs-y += arch/arm/mach-mvebu/

scripts/Makefile.spl:83:libs-y += $(if $(BOARDDIR),board/$(BOARDDIR)/)
scripts/Makefile.spl:91:libs-y += common/init/
scripts/Makefile.spl:105:libs-y += drivers/
scripts/Makefile.spl:108:libs-y += dts/
scripts/Makefile.spl:109:libs-y += fs/

u-boot-spl-main := $(libs-y)  

LDFLAGS_$(SPL_BIN) += -T u-boot-spl.lds $(LDFLAGS_FINAL)

cmd_u-boot-spl ?= \
	(								\
		cd $(obj) &&						\
		$(LD) $(KBUILD_LDFLAGS) $(LDFLAGS_$(@F))		\
		$(patsubst $(obj)/%,%,$(u-boot-spl-init))		\
		--whole-archive						\
			$(patsubst $(obj)/%,%,$(u-boot-spl-main))	\
			$(patsubst $(obj)/%,%,$(u-boot-spl-platdata))	\
		--no-whole-archive					\
		$(PLATFORM_LIBS) -Map $(SPL_BIN).map -o $(SPL_BIN)	\
	)
# $(LDFLAGS_$(@F)) 等价于 $(LDFLAGS_u-boot-spl) 

$(obj)/$(SPL_BIN)-nodtb.bin: $(obj)/$(SPL_BIN) FORCE
	$(call if_changed,objcopy)

FINAL_DTB_CONTAINER = $(obj)/$(SPL_BIN).dtb
$(obj)/dts/dt-$(SPL_NAME).dtb: dts/dt.dtb
	$(Q)$(MAKE) $(build)=$(obj)/dts spl_dtbs

$(obj)/$(SPL_BIN).dtb: $(obj)/dts/dt-$(SPL_NAME).dtb FORCE
	$(call if_changed,copy)
		
$(obj)/$(SPL_BIN)-dtb.bin: $(obj)/$(SPL_BIN)-nodtb.bin \
		$(if $(CONFIG_SPL_SEPARATE_BSS),,$(obj)/$(SPL_BIN)-pad.bin) \
		$(FINAL_DTB_CONTAINER)  FORCE
	$(call if_changed,cat)

$(obj)/$(SPL_BIN).bin: $(obj)/$(SPL_BIN)-dtb.bin FORCE
	$(call if_changed,copy)
	
$(obj)/$(SPL_BIN): $(u-boot-spl-platdata) $(u-boot-spl-init) \
		$(u-boot-spl-main) $(u-boot-spl-keep-syms-lto) \
		$(obj)/u-boot-spl.lds FORCE
	$(call if_changed,u-boot-spl)
```
u-boot-spl.lds 是 SPL 的链接脚本（Linker Script），它告诉链接器：**如何将 SPL 的各个目标文件中的代码段、数据段等组织起来，以及把它们放到什么内存地址。**

## 1.3 uboot 加载设备的基本流程
u-boot.bin = uboot + dtb-blob(FIT)
fdtdec_setup -> gd->fdt_blob = fdt_find_separate(); ->  fdt_blob = (ulong *)&_end;
            -> setup_multi_dtb_fit() -> locate_dtb_in_fit ->fdt_offset -> fit_find_config_node -> 调用board_fit_config_name_match 匹配设备树

