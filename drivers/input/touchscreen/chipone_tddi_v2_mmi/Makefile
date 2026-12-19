ccflags-y += -Wall
ccflags-y += -I$(srctree)/$(src)
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_ESD)),)
ccflags-y += -DCONFIG_CTS_ESD_PROTECTION
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_ENABLE_DOUBLE_TAP)),)
ccflags-y += -DCHIPONE_SENSOR_EN
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_NOTIFY_TOUCH_STATE)),)
ccflags-y += -DCHIPONE_SET_TOUCH_STATE
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_PANEL_NOTIFICATIONS)),)
ccflags-y += -DCHIPONE_CONFIG_PANEL_NOTIFICATIONS
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_GTP_LAST_TIME)),)
ccflags-y += -DCONFIG_GTP_LAST_TIME
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_DOUBLE_TAP_CTRL)),)
ccflags-y += -DCONFIG_BOARD_USES_DOUBLE_TAP_CTRL
endif
ifneq ($(filter m y,$(CONFIG_INPUT_TOUCHSCREEN_MMI)),)
ccflags-y += -DCONFIG_INPUT_TOUCHSCREEN_MMI
endif
ccflags-y += -DCFG_CTS_FOR_GKI
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_STOWED_MODE_EN)),)
ccflags-y += -DCTS_STOWED_MODE_EN
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_PM_BRL_SPI)),)
ccflags-y += -DTOUCHSCREEN_PM_BRL_SPI
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI_CHECK_DEVICE_BOOTMODE)),)
ccflags-y += -DCTS_CHECK_DEVICE_BOOTMODE
endif

chipone_tddi_v2_mmi-y := cts_driver.o
chipone_tddi_v2_mmi-y += cts_core.o
chipone_tddi_v2_mmi-y += cts_sfctrlv2.o
chipone_tddi_v2_mmi-y += cts_spi_flash.o
chipone_tddi_v2_mmi-y += cts_firmware.o
chipone_tddi_v2_mmi-y += cts_test.o
chipone_tddi_v2_mmi-y += cts_charger_detect.o
chipone_tddi_v2_mmi-y += cts_earjack_detect.o
chipone_tddi_v2_mmi-y += cts_tcs.o
chipone_tddi_v2_mmi-y += cts_platform.o
chipone_tddi_v2_mmi-y += cts_tool.o
chipone_tddi_v2_mmi-y += cts_sysfs.o
chipone_tddi_v2_mmi-y += cts_strerror.o
chipone_tddi_v2_mmi-y += cts_oem.o
obj-$(CONFIG_TOUCHSCREEN_CHIPONE_V2_MMI) += chipone_tddi_v2_mmi.o
