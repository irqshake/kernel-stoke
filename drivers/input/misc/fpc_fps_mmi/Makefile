ccflags-y += -Wall
ifneq ($(filter m y,$(CONFIG_INPUT_MISC_FPC1020_SAVE_TO_CLASS_DEVICE)),)
ccflags-y += -DCONFIG_INPUT_MISC_FPC1020_SAVE_TO_CLASS_DEVICE
endif
ifneq ($(filter m y,$(CONFIG_INPUT_MISC_FPC1020_SUPPORT_PIN_CTRL)),)
ccflags-y += -DSUPPORT_PIN_CTRL
endif

fpc1020_mmi-y += fpc1020_tee.o
obj-$(CONFIG_INPUT_MISC_FPC1020) += fpc1020_mmi.o
