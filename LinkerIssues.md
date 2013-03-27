* `cx23885_input_rx_work_handler` imported and exported with different signatures, not detected by linker and not problematic in practice: `drivers/media/video/cx23885/cx23885-input` and `drivers/media/video/cx23885/cx23885-ir`



two drivers export the same method:
```
MlmeThread when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_RT2870 | CONFIG_STAGING & CONFIG_RT2870 & !CONFIG_VT6655
	MlmeThread: (*void) => signed int		if CONFIG_STAGING & CONFIG_RT2870		at l/drivers/staging/rt2870/usb_main_dev:0:0
	MlmeThread: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/device_main:0:0
```