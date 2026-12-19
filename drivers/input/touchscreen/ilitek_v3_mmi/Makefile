ccflags-y += -Wall
ccflags-y += -I$(srctree)/$(src)
ccflags-y += -I$(srctree)/$(src)/firmware
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_ENABLE_DOUBLE_TAP)),)
ccflags-y += -DILI_SENSOR_EN
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_USES_DOUBLE_TAP_CTRL)),)
ccflags-y += -DILI_DOUBLE_TAP_CTRL
ccflags-y += -DILI_PRIMARY_NODE
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_SET_TOUCH_STATE)),)
ccflags-y += -DILI_SET_TOUCH_STATE
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_PANEL_NOTIFICATIONS)),)
ccflags-y += -DILI_CONFIG_PANEL_NOTIFICATIONS
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_RESUME_BY_DDI)),)
ccflags-y += -DILI_CONFIG_RESUME_BY_DDI
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_CHARGER)),)
ccflags-y += -DILI_CONFIG_MTK_CHARGER
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_ESD)),)
ccflags-y += -DILI_CONFIG_ESD
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_MTK_CHECK_PANEL)),)
ccflags-y += -DILI_MTK_CHECK_PANEL
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_MULTI_TP_MODULE)),)
ccflags-y += -DILI_TP_MODULE_EN
endif
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_LAST_TIME)),)
ccflags-y += -DILI_TOUCH_LAST_TIME
endif
ifneq ($(filter m y,$(CONFIG_INPUT_TOUCHSCREEN_MMI)),)
ccflags-y += -DCONFIG_INPUT_TOUCHSCREEN_MMI
endif
ccflags-y += -DGKI_EN_FLAG
ifneq ($(filter m y,$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI_STOWED_MODE_EN)),)
ccflags-y += -DILI_STOWED_MODE_EN
endif

ilitek_v3_mmi-y := ilitek_v3.o
ilitek_v3_mmi-y += ilitek_v3_spi.o
ilitek_v3_mmi-y += ilitek_v3_qcom.o
ilitek_v3_mmi-y += ilitek_v3_ic.o
ilitek_v3_mmi-y += ilitek_v3_touch.o
ilitek_v3_mmi-y += ilitek_v3_mp.o
ilitek_v3_mmi-y += ilitek_v3_hostdl.o
ilitek_v3_mmi-y += ilitek_v3_node.o
obj-$(CONFIG_TOUCHSCREEN_ILITEK_V3_MMI) += ilitek_v3_mmi.o
