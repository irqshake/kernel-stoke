ccflags-y += -Wall
ccflags-y += -DCONFIG_ZRAM_5_4
ifneq ($(filter m y,$(CONFIG_HYBRIDSWAP_ZRAM)),)
ccflags-y += -DCONFIG_HYBRIDSWAP_ZRAM
endif
ifneq ($(filter m y,$(CONFIG_HYBRIDSWAP_ZRAM_WRITEBACK)),)
ccflags-y += -DCONFIG_HYBRIDSWAP_ZRAM_WRITEBACK
endif
ifneq ($(filter m y,$(CONFIG_HYBRIDSWAP)),)
ccflags-y += -DCONFIG_HYBRIDSWAP
endif
ifneq ($(filter m y,$(CONFIG_HYBRIDSWAP_SWAPD)),)
ccflags-y += -DCONFIG_HYBRIDSWAP_SWAPD
endif
ifneq ($(filter m y,$(CONFIG_HYBRIDSWAP_CORE)),)
ccflags-y += -DCONFIG_HYBRIDSWAP_CORE
endif

moto_swap-y := zram-5.4/zram_drv.o
moto_swap-y += hybridswap/hybridswap_main.o
moto_swap-y += hybridswap/hybridswap_eswap.o
ifneq ($(filter m y,$(CONFIG_HYBRIDSWAP_ASYNC_COMPRESS)),)
moto_swap-y += hybridswap/hybridswap_akcompress.o
endif
moto_swap-y += hybridswap/hybridswap_swapd.o
moto_swap-y += zram-5.4/zcomp.o
obj-$(CONFIG_MOTO_SWAP) += moto_swap.o
