# SPDX-License-Identifier: GPL-2.0-only
ccflags-y += -DTMS_DEBUGER_LOGGER=1 -DTMS_DEBUGER_CHECKER=1

obj-$(CONFIG_TMS_NFC_DEVICE) += tms_device_modules.o
tms_device_modules-y := tms_common.o debuger/debuger.o debuger/logger.o \
			debuger/checker.o nfc/nfc_common.o nfc/nfc_driver.o
ifdef CONFIG_TMS_GUIDE_DEVICE
tms_device_modules-y += guidev/guide_driver.o
endif
