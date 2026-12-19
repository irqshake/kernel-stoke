ccflags-y += -Wall
ifneq ($(filter m y,$(CONFIG_QG_LEGACY)),)
ccflags-y += -DCONFIG_QG_LEGACY
endif

obj-$(CONFIG_MMI_SMBCHARGER_IIO) += mmi-smbcharger-iio.o
