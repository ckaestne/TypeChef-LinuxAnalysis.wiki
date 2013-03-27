* `cx23885_input_rx_work_handler` imported and exported with different signatures, not detected by linker and not problematic in practice: `drivers/media/video/cx23885/cx23885-input` and `drivers/media/video/cx23885/cx23885-ir`









need to investigate:
```
** processing drivers/staging/vt6656 **
parsing
33 files
composing
total composition time: 105
. * RFvRSSITodBm when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	RFvRSSITodBm: (*struct __device_info, unsigned char, *signed long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rf:0:0
	RFvRSSITodBm: (*struct __device_info, unsigned char, *signed long) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rf:0:0
 * PSvEnablePowerSaving when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	PSvEnablePowerSaving: (*void, unsigned short) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/power:0:0
	PSvEnablePowerSaving: (*void, unsigned short) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/power:0:0
 * vMgrObjectInit when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrObjectInit: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrObjectInit: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * BSSvRemoveOneNode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvRemoveOneNode: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvRemoveOneNode: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * PSbIsNextTBTTWakeUp when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	PSbIsNextTBTTWakeUp: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/power:0:0
	PSbIsNextTBTTWakeUp: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/power:0:0
 * TKIPvMixKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	TKIPvMixKey: (*unsigned char, *unsigned char, unsigned short, unsigned long, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tkip:0:0
	TKIPvMixKey: (*unsigned char, *unsigned char, unsigned short, unsigned long, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tkip:0:0
 * BSSvClearAnyBSSJoinRecord when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvClearAnyBSSJoinRecord: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvClearAnyBSSJoinRecord: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * BSSvSecondTxData when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvSecondTxData: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wcmd:0:0
	BSSvSecondTxData: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wcmd:0:0
 * WCTLuSearchDFCB when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WCTLuSearchDFCB: (*struct __device_info, *struct tagS802_11Header) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wctl:0:0
	WCTLuSearchDFCB: (*struct __device_info, *struct tagS802_11Header) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wctl:0:0
 * CARDvUpdateNextTBTT when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDvUpdateNextTBTT: (unsigned long, union tagUQuadWord, unsigned short) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDvUpdateNextTBTT: (*void, union tagUQuadWord, unsigned short) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * BSSvCreateOneNode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvCreateOneNode: (*void, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvCreateOneNode: (*void, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * iwctl_giwpower when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwpower: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwpower: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * bScheduleCommand when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	bScheduleCommand: (*void, unsigned int, *unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wcmd:0:0
	bScheduleCommand: (*void, unsigned int, *unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wcmd:0:0
 * iwctl_giwauth when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwauth: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwauth: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * vMgrEncodeAuthen when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeAuthen: (*struct tagWLAN_FR_AUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeAuthen: (*struct tagWLAN_FR_AUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * device_alloc_frag_buf when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	device_alloc_frag_buf: (*struct __device_info, *struct tagSDeFragControlBlock) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/device_main:0:0
	device_alloc_frag_buf: (*struct __device_info, *struct tagSDeFragControlBlock) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/main_usb:0:0
 * KeybRemoveKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybRemoveKey: (*struct tagSKeyManagement, *unsigned char, unsigned long, unsigned long) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybRemoveKey: (*void, *struct tagSKeyManagement, *unsigned char, unsigned long) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * vMgrEncodeAssocResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeAssocResponse: (*struct tagWLAN_FR_ASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeAssocResponse: (*struct tagWLAN_FR_ASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * vMgrEncodeAssocRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeAssocRequest: (*struct tagWLAN_FR_ASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeAssocRequest: (*struct tagWLAN_FR_ASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * csBeacon_xmit when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	csBeacon_xmit: (*struct __device_info, *struct tagSTxMgmtPacket) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rxtx:0:0
	csBeacon_xmit: (*struct __device_info, *struct tagSTxMgmtPacket) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rxtx:0:0
 * MIC_vGetMIC when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MIC_vGetMIC: (*unsigned long, *unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/michael:0:0
	MIC_vGetMIC: (*unsigned long, *unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/michael:0:0
 * RFbSetPower when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	RFbSetPower: (*struct __device_info, unsigned int, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rf:0:0
	RFbSetPower: (*struct __device_info, unsigned int, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rf:0:0
 * SubBytes when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	SubBytes: (*unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	SubBytes: (*unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * iwctl_giwsens when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwsens: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwsens: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * KeybSetDefaultKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybSetDefaultKey: (*struct tagSKeyManagement, unsigned long, unsigned long, *union tagUQuadWord, *unsigned char, unsigned char, unsigned long, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybSetDefaultKey: (*void, *struct tagSKeyManagement, unsigned long, unsigned long, *union tagUQuadWord, *unsigned char, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * RATEvParseMaxRate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	RATEvParseMaxRate: (*void, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, signed int, *unsigned short, *unsigned short, *unsigned short, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/datarate:0:0
	RATEvParseMaxRate: (*void, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, signed int, *unsigned short, *unsigned short, *unsigned short, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/datarate:0:0
 * vMgrDeAuthenBeginSta when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDeAuthenBeginSta: (*void, *struct tagSMgmtObject, *unsigned char, unsigned short, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrDeAuthenBeginSta: (*void, *struct tagSMgmtObject, *unsigned char, unsigned short, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * ShiftRows when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	ShiftRows: (*unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	ShiftRows: (*unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * BBvSetDeepSleep when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvSetDeepSleep: (unsigned long, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvSetDeepSleep: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * vMgrAssocBeginSta when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrAssocBeginSta: (*void, *struct tagSMgmtObject, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrAssocBeginSta: (*void, *struct tagSMgmtObject, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * WPAb_Is_RSN when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPAb_Is_RSN: (*struct tagWLAN_IE_RSN_EXT) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa:0:0
	WPAb_Is_RSN: (*struct tagWLAN_IE_RSN_EXT) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa:0:0
 * KeybRemoveAllKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybRemoveAllKey: (*struct tagSKeyManagement, *unsigned char, unsigned long) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybRemoveAllKey: (*void, *struct tagSKeyManagement, *unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * iwctl_giwretry when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwretry: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwretry: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * iwctl_giwrate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwrate: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwrate: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * iwctl_giwgenie when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwgenie: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwgenie: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * private_ioctl when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	private_ioctl: (*struct __device_info, *struct ifreq) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/ioctl:0:0
	private_ioctl: (*struct __device_info, *struct ifreq) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/ioctl:0:0
 * vMgrDecodeAssocRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeAssocRequest: (*struct tagWLAN_FR_ASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeAssocRequest: (*struct tagWLAN_FR_ASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * PSbSendNullPacket when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	PSbSendNullPacket: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/power:0:0
	PSbSendNullPacket: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/power:0:0
 * MACvDisableKeyEntry when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MACvDisableKeyEntry: (unsigned long, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mac:0:0
	MACvDisableKeyEntry: (*struct __device_info, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mac:0:0
 * vMgrEncodeReassocResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeReassocResponse: (*struct tagWLAN_FR_REASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeReassocResponse: (*struct tagWLAN_FR_REASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * iwctl_siwpower when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwpower: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwpower: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * hostap_set_hostapd when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	hostap_set_hostapd: (*struct __device_info, signed int, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/hostap:0:0
	hostap_set_hostapd: (*struct __device_info, signed int, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/hostap:0:0
 * vFlush_PMKID_Candidate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vFlush_PMKID_Candidate: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vFlush_PMKID_Candidate: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * iwctl_siwrts when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwrts: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwrts: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * BBvSetShortSlotTime when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvSetShortSlotTime: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvSetShortSlotTime: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * vUpdateIFS when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vUpdateIFS: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	vUpdateIFS: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * iwctl_siwauth when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwauth: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwauth: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * CARDbIsOFDMinBasicRate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbIsOFDMinBasicRate: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbIsOFDMinBasicRate: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * vMgrEncodeDisassociation when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeDisassociation: (*struct tagWLAN_FR_DISASSOC) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeDisassociation: (*struct tagWLAN_FR_DISASSOC) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * iwctl_giwscan when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwscan: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwscan: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * s_MgrMakeAssocResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_MgrMakeAssocResponse: (*struct __device_info, *struct tagSMgmtObject, unsigned short, unsigned short, unsigned short, *unsigned char, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	s_MgrMakeAssocResponse: (*struct __device_info, *struct tagSMgmtObject, unsigned short, unsigned short, unsigned short, *unsigned char, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * ETHbyGetHashIndexByCrc32 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	ETHbyGetHashIndexByCrc32: (*unsigned char) => unsigned char		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tether:0:0
	ETHbyGetHashIndexByCrc32: (*unsigned char) => unsigned char		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tether:0:0
 * rc4_encrypt when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	rc4_encrypt: (*struct {Map()}, *unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rc4:0:0
	rc4_encrypt: (*struct {Map()}, *unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rc4:0:0
 * STAvUpdateTDStatCounter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvUpdateTDStatCounter: (*struct tagSStatCounter, unsigned char, unsigned char, *unsigned char, unsigned int, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvUpdateTDStatCounter: (*struct tagSStatCounter, unsigned char, unsigned char, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * RATEuSetIE when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	RATEuSetIE: (*struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, unsigned int) => unsigned char		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/datarate:0:0
	RATEuSetIE: (*struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, unsigned int) => unsigned char		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/datarate:0:0
 * BSSvSecondCallBack when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvSecondCallBack: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvSecondCallBack: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * iwctl_giwfrag when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwfrag: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwfrag: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * vCommandTimerWait when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vCommandTimerWait: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wcmd:0:0
	vCommandTimerWait: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wcmd:0:0
 * vMgrDecodeDisassociation when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeDisassociation: (*struct tagWLAN_FR_DISASSOC) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeDisassociation: (*struct tagWLAN_FR_DISASSOC) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * xor_32 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	xor_32: (*unsigned char, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	xor_32: (*unsigned char, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * iwctl_siwscan when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwscan: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwscan: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * iwctl_siwfreq when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwfreq: (*struct net_device, *struct iw_request_info, *struct iw_freq, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwfreq: (*struct net_device, *struct iw_request_info, *struct iw_freq, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * rotr1 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	rotr1: (unsigned int) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tkip:0:0
	rotr1: (unsigned int) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tkip:0:0
 * ChannelValid when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	ChannelValid: (unsigned int, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	ChannelValid: (unsigned int, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/channel:0:0
 * iwctl_siwgenie when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwgenie: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwgenie: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * STAvUpdateRDStatCounterEx when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvUpdateRDStatCounterEx: (*struct tagSStatCounter, unsigned char, unsigned char, unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvUpdateRDStatCounterEx: (*struct tagSStatCounter, unsigned char, unsigned char, unsigned char, unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * WPA_SearchRSN when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPA_SearchRSN: (unsigned char, unsigned char, *struct tagKnownBSS) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa:0:0
	WPA_SearchRSN: (unsigned char, unsigned char, *struct tagKnownBSS) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa:0:0
 * CARDbChannelSwitch when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbChannelSwitch: (*void, unsigned char, unsigned char, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbChannelSwitch: (*void, unsigned char, unsigned char, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * s_uCalculateLinkQual when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_uCalculateLinkQual: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	s_uCalculateLinkQual: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * AddRoundKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	AddRoundKey: (*unsigned char, signed int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	AddRoundKey: (*unsigned char, signed int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * BSSvUpdateAPNode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvUpdateAPNode: (*void, *unsigned short, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvUpdateAPNode: (*void, *unsigned short, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * vMgrEncodeProbeResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeProbeResponse: (*struct tagWLAN_FR_PROBERESP) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeProbeResponse: (*struct tagWLAN_FR_PROBERESP) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * CARDbRadioPowerOff when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbRadioPowerOff: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbRadioPowerOff: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * KeyvRemoveWEPKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeyvRemoveWEPKey: (*struct tagSKeyManagement, unsigned long, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeyvRemoveWEPKey: (*void, *struct tagSKeyManagement, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * WCTLuInsertDFCB when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WCTLuInsertDFCB: (*struct __device_info, *struct tagS802_11Header) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wctl:0:0
	WCTLuInsertDFCB: (*struct __device_info, *struct tagS802_11Header) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wctl:0:0
 * BBuGetFrameTime when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBuGetFrameTime: (unsigned char, unsigned char, unsigned int, unsigned short) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBuGetFrameTime: (unsigned char, unsigned char, unsigned int, unsigned short) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * IFRFbWriteEmbeded when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	IFRFbWriteEmbeded: (unsigned long, unsigned long) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rf:0:0
	IFRFbWriteEmbeded: (*struct __device_info, unsigned long) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rf:0:0
 * iwctl_siwap when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwap: (*struct net_device, *struct iw_request_info, *struct sockaddr, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwap: (*struct net_device, *struct iw_request_info, *struct sockaddr, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * bMgrPrepareBeaconToSend when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	bMgrPrepareBeaconToSend: (*void, *struct tagSMgmtObject) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	bMgrPrepareBeaconToSend: (*void, *struct tagSMgmtObject) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * MIC_vInit when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MIC_vInit: (unsigned long, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/michael:0:0
	MIC_vInit: (unsigned long, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/michael:0:0
 * KeyvRemoveAllWEPKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeyvRemoveAllWEPKey: (*struct tagSKeyManagement, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeyvRemoveAllWEPKey: (*void, *struct tagSKeyManagement) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * iwctl_siwessid when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwessid: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwessid: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * tkip_sbox when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	tkip_sbox: (unsigned int) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tkip:0:0
	tkip_sbox: (unsigned int) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tkip:0:0
 * vMgrEncodeIBSSATIM when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeIBSSATIM: (*struct tagWLAN_FR_IBSSATIM) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeIBSSATIM: (*struct tagWLAN_FR_IBSSATIM) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * STAvUpdate802_11Counter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvUpdate802_11Counter: (*struct tagSDot11Counters, *struct tagSStatCounter, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvUpdate802_11Counter: (*struct tagSDot11Counters, *struct tagSStatCounter, unsigned char, unsigned char, unsigned char, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * s_MgrMakeAssocRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_MgrMakeAssocRequest: (*struct __device_info, *struct tagSMgmtObject, *unsigned char, unsigned short, unsigned short, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	s_MgrMakeAssocRequest: (*struct __device_info, *struct tagSMgmtObject, *unsigned char, unsigned short, unsigned short, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * vMgrAuthenBeginSta when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrAuthenBeginSta: (*void, *struct tagSMgmtObject, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrAuthenBeginSta: (*void, *struct tagSMgmtObject, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * iwctl_giwessid when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwessid: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwessid: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * BBvLoopbackOff when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvLoopbackOff: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvLoopbackOff: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * s_MgrMakeProbeResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_MgrMakeProbeResponse: (*struct __device_info, *struct tagSMgmtObject, unsigned short, unsigned short, unsigned int, unsigned short, *unsigned char, *struct tagWLAN_IE_SSID, *unsigned char, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, unsigned char) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	s_MgrMakeProbeResponse: (*struct __device_info, *struct tagSMgmtObject, unsigned short, unsigned short, unsigned int, unsigned short, *unsigned char, *struct tagWLAN_IE_SSID, *unsigned char, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, unsigned char) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * s_MgrMakeProbeRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_MgrMakeProbeRequest: (*struct __device_info, *struct tagSMgmtObject, *unsigned char, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wcmd:0:0
	s_MgrMakeProbeRequest: (*struct __device_info, *struct tagSMgmtObject, *unsigned char, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wcmd:0:0
 * iwctl_giwencode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwencode: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwencode: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * vMgrEncodeReassocRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeReassocRequest: (*struct tagWLAN_FR_REASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeReassocRequest: (*struct tagWLAN_FR_REASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * hostap_ioctl when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	hostap_ioctl: (*struct __device_info, *struct iw_point) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/hostap:0:0
	hostap_ioctl: (*struct __device_info, *struct iw_point) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/hostap:0:0
 * KeybGetKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybGetKey: (*struct tagSKeyManagement, *unsigned char, unsigned long, **struct tagSKeyItem) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybGetKey: (*struct tagSKeyManagement, *unsigned char, unsigned long, **struct tagSKeyItem) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * WPA2_ClearRSN when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPA2_ClearRSN: (*struct tagKnownBSS) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa2:0:0
	WPA2_ClearRSN: (*struct tagKnownBSS) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa2:0:0
 * WCTLbHandleFragment when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WCTLbHandleFragment: (*struct __device_info, *struct tagS802_11Header, unsigned int, signed int, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wctl:0:0
	WCTLbHandleFragment: (*struct __device_info, *struct tagS802_11Header, unsigned int, signed int, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wctl:0:0
 * BSSvClearBSSList when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvClearBSSList: (*void, signed int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvClearBSSList: (*void, signed int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * iwctl_giwencodeext when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwencodeext: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwencodeext: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * PSvDisablePowerSaving when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	PSvDisablePowerSaving: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/power:0:0
	PSvDisablePowerSaving: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/power:0:0
 * MACvWriteMultiAddr when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MACvWriteMultiAddr: (unsigned long, unsigned int, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mac:0:0
	MACvWriteMultiAddr: (*struct __device_info, unsigned int, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mac:0:0
 * BBvExitDeepSleep when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvExitDeepSleep: (unsigned long, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvExitDeepSleep: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * MACvSetKeyEntry when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MACvSetKeyEntry: (unsigned long, unsigned short, unsigned int, unsigned int, *unsigned char, *unsigned long, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mac:0:0
	MACvSetKeyEntry: (*struct __device_info, unsigned short, unsigned int, unsigned int, *unsigned char, *unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mac:0:0
 * vMgrDecodeProbeResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeProbeResponse: (*struct tagWLAN_FR_PROBERESP) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeProbeResponse: (*struct tagWLAN_FR_PROBERESP) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * KeyvInitTable when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeyvInitTable: (*struct tagSKeyManagement, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeyvInitTable: (*void, *struct tagSKeyManagement) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * BBvCaculateParameter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvCaculateParameter: (*struct __device_info, unsigned int, unsigned short, unsigned char, *unsigned short, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvCaculateParameter: (*struct __device_info, unsigned int, unsigned short, unsigned char, *unsigned short, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * wpa_set_wpadev when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	wpa_set_wpadev: (*struct __device_info, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpactl:0:0
	wpa_set_wpadev: (*struct __device_info, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpactl:0:0
 * DATARATEbyGetRateIdx when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	DATARATEbyGetRateIdx: (unsigned char) => unsigned char		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/datarate:0:0
	DATARATEbyGetRateIdx: (unsigned char) => unsigned char		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/datarate:0:0
 * iwctl_siwretry when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwretry: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwretry: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * RATEvTxRateFallBack when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	RATEvTxRateFallBack: (*void, *struct tagKnownNodeDB) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/datarate:0:0
	RATEvTxRateFallBack: (*void, *struct tagKnownNodeDB) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/datarate:0:0
 * iwctl_giwrange when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwrange: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwrange: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * iwctl_giwap when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwap: (*struct net_device, *struct iw_request_info, *struct sockaddr, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwap: (*struct net_device, *struct iw_request_info, *struct sockaddr, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * vMgrDecodeDeauthen when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeDeauthen: (*struct tagWLAN_FR_DEAUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeDeauthen: (*struct tagWLAN_FR_DEAUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * MACbShutdown when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MACbShutdown: (unsigned long) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mac:0:0
	MACbShutdown: (*struct __device_info) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mac:0:0
 * vMgrEncodeProbeRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeProbeRequest: (*struct tagWLAN_FR_PROBEREQ) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeProbeRequest: (*struct tagWLAN_FR_PROBEREQ) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * bAdd_PMKID_Candidate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	bAdd_PMKID_Candidate: (*void, *unsigned char, *struct tagSRSNCapObject) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	bAdd_PMKID_Candidate: (*void, *unsigned char, *struct tagSRSNCapObject) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * xor_128 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	xor_128: (*unsigned char, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	xor_128: (*unsigned char, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * wpa_ioctl when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	wpa_ioctl: (*struct __device_info, *struct iw_point) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpactl:0:0
	wpa_ioctl: (*struct __device_info, *struct iw_point) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpactl:0:0
 * iwctl_siwencode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwencode: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwencode: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * MACvSetMultiAddrByHash when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MACvSetMultiAddrByHash: (unsigned long, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mac:0:0
	MACvSetMultiAddrByHash: (*struct __device_info, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mac:0:0
 * CARDvSetFirstNextTBTT when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDvSetFirstNextTBTT: (unsigned long, unsigned short) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDvSetFirstNextTBTT: (*void, unsigned short) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * STAvClear802_11Counter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvClear802_11Counter: (*struct tagSDot11Counters) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvClear802_11Counter: (*struct tagSDot11Counters) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * CARDqGetNextTBTT when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDqGetNextTBTT: (union tagUQuadWord, unsigned short) => union tagUQuadWord		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDqGetNextTBTT: (union tagUQuadWord, unsigned short) => union tagUQuadWord		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * BSSvUpdateNodeTxCounter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvUpdateNodeTxCounter: (*void, unsigned char, unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvUpdateNodeTxCounter: (*void, *struct tagSStatCounter, unsigned char, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * vMgrDecodeAuthen when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeAuthen: (*struct tagWLAN_FR_AUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeAuthen: (*struct tagWLAN_FR_AUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * KeybCheckPairewiseKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybCheckPairewiseKey: (*struct tagSKeyManagement, **struct tagSKeyItem) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybCheckPairewiseKey: (*struct tagSKeyManagement, **struct tagSKeyItem) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * CARDqGetTSFOffset when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDqGetTSFOffset: (unsigned char, union tagUQuadWord, union tagUQuadWord) => union tagUQuadWord		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDqGetTSFOffset: (unsigned char, union tagUQuadWord, union tagUQuadWord) => union tagUQuadWord		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * KeybSetAllGroupKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybSetAllGroupKey: (*struct tagSKeyManagement, unsigned long, unsigned long, *union tagUQuadWord, *unsigned char, unsigned char, unsigned long, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybSetAllGroupKey: (*void, *struct tagSKeyManagement, unsigned long, unsigned long, *union tagUQuadWord, *unsigned char, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * vMgrRxManagePacket when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrRxManagePacket: (*void, *struct tagSMgmtObject, *struct tagSRxMgmtPacket) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrRxManagePacket: (*void, *struct tagSMgmtObject, *struct tagSRxMgmtPacket) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * ETHbIsBufferCrc32Ok when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	ETHbIsBufferCrc32Ok: (*unsigned char, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tether:0:0
	ETHbIsBufferCrc32Ok: (*unsigned char, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tether:0:0
 * iwctl_giwfreq when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwfreq: (*struct net_device, *struct iw_request_info, *struct iw_freq, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwfreq: (*struct net_device, *struct iw_request_info, *struct iw_freq, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * wpa_set_keys when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	wpa_set_keys: (*struct __device_info, *void, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpactl:0:0
	wpa_set_keys: (*struct __device_info, *void, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpactl:0:0
 * WPA2vParseRSN when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPA2vParseRSN: (*struct tagKnownBSS, *struct tagWLAN_IE_RSN) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa2:0:0
	WPA2vParseRSN: (*struct tagKnownBSS, *struct tagWLAN_IE_RSN) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa2:0:0
 * rc4_byte when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	rc4_byte: (*struct {Map()}) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rc4:0:0
	rc4_byte: (*struct {Map()}) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rc4:0:0
 * AESbGenCCMP when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	AESbGenCCMP: (*unsigned char, *unsigned char, unsigned short) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	AESbGenCCMP: (*unsigned char, *unsigned char, unsigned short) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * CARDbAddBasicRate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbAddBasicRate: (*void, unsigned short) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbAddBasicRate: (*void, unsigned short) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * s_vCheckSensitivity when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_vCheckSensitivity: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	s_vCheckSensitivity: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * vMgrReAssocBeginSta when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrReAssocBeginSta: (*void, *struct tagSMgmtObject, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrReAssocBeginSta: (*void, *struct tagSMgmtObject, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * iwctl_siwmode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwmode: (*struct net_device, *struct iw_request_info, *unsigned int, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwmode: (*struct net_device, *struct iw_request_info, *unsigned int, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * BBvSoftwareReset when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvSoftwareReset: (unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvSoftwareReset: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * iwctl_get_wireless_stats when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_get_wireless_stats: (*struct net_device) => *struct iw_statistics		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_get_wireless_stats: (*struct net_device) => *struct iw_statistics		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * vMgrEncodeDeauthen when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeDeauthen: (*struct tagWLAN_FR_DEAUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeDeauthen: (*struct tagWLAN_FR_DEAUTHEN) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * iwctl_siwmlme when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwmlme: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwmlme: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * MIC_vUnInit when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MIC_vUnInit: (void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/michael:0:0
	MIC_vUnInit: (void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/michael:0:0
 * MIC_vAppend when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MIC_vAppend: (*unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/michael:0:0
	MIC_vAppend: (*unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/michael:0:0
 * iwctl_giwmode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwmode: (*struct net_device, *struct iw_request_info, *unsigned int, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwmode: (*struct net_device, *struct iw_request_info, *unsigned int, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * WPA2uSetIEs when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPA2uSetIEs: (*void, *struct tagWLAN_IE_RSN) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa2:0:0
	WPA2uSetIEs: (*void, *struct tagWLAN_IE_RSN) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa2:0:0
 * WPA_ParseRSN when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPA_ParseRSN: (*struct tagKnownBSS, *struct tagWLAN_IE_RSN_EXT) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa:0:0
	WPA_ParseRSN: (*struct tagKnownBSS, *struct tagWLAN_IE_RSN_EXT) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa:0:0
 * s_MgrMakeReAssocRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_MgrMakeReAssocRequest: (*struct __device_info, *struct tagSMgmtObject, *unsigned char, unsigned short, unsigned short, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	s_MgrMakeReAssocRequest: (*struct __device_info, *struct tagSMgmtObject, *unsigned char, unsigned short, unsigned short, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * vResetCommandTimer when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vResetCommandTimer: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wcmd:0:0
	vResetCommandTimer: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wcmd:0:0
 * BSSpAddrIsInBSSList when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSpAddrIsInBSSList: (*void, *unsigned char, *struct tagWLAN_IE_SSID) => *struct tagKnownBSS		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSpAddrIsInBSSList: (*void, *unsigned char, *struct tagWLAN_IE_SSID) => *struct tagKnownBSS		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * vMgrCreateOwnIBSS when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrCreateOwnIBSS: (*void, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrCreateOwnIBSS: (*void, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * BSSvClearNodeDBTable when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvClearNodeDBTable: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvClearNodeDBTable: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * vMgrJoinBSSBegin when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrJoinBSSBegin: (*void, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrJoinBSSBegin: (*void, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * TimerSQ3CallBack when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	TimerSQ3CallBack: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	TimerSQ3CallBack: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * CARDvUpdateBasicTopRate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDvUpdateBasicTopRate: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDvUpdateBasicTopRate: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * vMgrDecodeReassocResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeReassocResponse: (*struct tagWLAN_FR_REASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeReassocResponse: (*struct tagWLAN_FR_REASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * KeybGetTransmitKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybGetTransmitKey: (*struct tagSKeyManagement, *unsigned char, unsigned long, **struct tagSKeyItem) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybGetTransmitKey: (*struct tagSKeyManagement, *unsigned char, unsigned long, **struct tagSKeyItem) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * STAvUpdateRDStatCounter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvUpdateRDStatCounter: (*struct tagSStatCounter, unsigned char, unsigned char, unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvUpdateRDStatCounter: (*struct tagSStatCounter, unsigned char, unsigned char, unsigned char, unsigned char, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * vDMA0_tx_80211 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vDMA0_tx_80211: (*struct __device_info, *struct sk_buff, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rxtx:0:0
	vDMA0_tx_80211: (*struct __device_info, *struct sk_buff) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rxtx:0:0
 * csMgmt_xmit when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	csMgmt_xmit: (*struct __device_info, *struct tagSTxMgmtPacket) => unsigned int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rxtx:0:0
	csMgmt_xmit: (*struct __device_info, *struct tagSTxMgmtPacket) => unsigned int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rxtx:0:0
 * CARDbyGetPktType when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbyGetPktType: (*void) => unsigned char		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbyGetPktType: (*void) => unsigned char		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * RFbRawSetPower when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	RFbRawSetPower: (*struct __device_info, unsigned char, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rf:0:0
	RFbRawSetPower: (*struct __device_info, unsigned char, unsigned int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rf:0:0
 * iwctl_siwfrag when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwfrag: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwfrag: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * s_vResetCounter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_vResetCounter: (*struct tagKnownNodeDB) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/datarate:0:0
	s_vResetCounter: (*struct tagKnownNodeDB) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/datarate:0:0
 * CRCdwGetCrc32Ex when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CRCdwGetCrc32Ex: (*unsigned char, unsigned int, unsigned long) => unsigned long		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tcrc:0:0
	CRCdwGetCrc32Ex: (*unsigned char, unsigned int, unsigned long) => unsigned long		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tcrc:0:0
 * WPA_ClearRSN when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WPA_ClearRSN: (*struct tagKnownBSS) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wpa:0:0
	WPA_ClearRSN: (*struct tagKnownBSS) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wpa:0:0
 * iwctl_giwrts when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwrts: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwrts: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * PSvSendPSPOLL when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	PSvSendPSPOLL: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/power:0:0
	PSvSendPSPOLL: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/power:0:0
 * BBvSetVGAGainOffset when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvSetVGAGainOffset: (*struct __device_info, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvSetVGAGainOffset: (*struct __device_info, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * CRCdwGetCrc32 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CRCdwGetCrc32: (*unsigned char, unsigned int) => unsigned long		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tcrc:0:0
	CRCdwGetCrc32: (*unsigned char, unsigned int) => unsigned long		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tcrc:0:0
 * iwctl_giwnwid when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwnwid: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwnwid: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * MixColumns when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MixColumns: (*unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	MixColumns: (*unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * AESv128 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	AESv128: (*unsigned char, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/aes_ccmp:0:0
	AESv128: (*unsigned char, *unsigned char, *unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/aes_ccmp:0:0
 * CARDvSetRSPINF when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDvSetRSPINF: (*void, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDvSetRSPINF: (*void, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * vMgrDecodeProbeRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeProbeRequest: (*struct tagWLAN_FR_PROBEREQ) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeProbeRequest: (*struct tagWLAN_FR_PROBEREQ) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * iwctl_giwaplist when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwaplist: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwaplist: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * BSSvAddMulticastNode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSvAddMulticastNode: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSvAddMulticastNode: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * iwctl_siwrate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwrate: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwrate: (*struct net_device, *struct iw_request_info, *struct iw_param, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * MACvSetMISCFifo when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	MACvSetMISCFifo: (unsigned long, unsigned short, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mac:0:0
	MACvSetMISCFifo: (*struct __device_info, unsigned short, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mac:0:0
 * s_vCheckPreEDThreshold when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_vCheckPreEDThreshold: (*void) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	s_vCheckPreEDThreshold: (*void) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * s_MgrMakeReAssocResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	s_MgrMakeReAssocResponse: (*struct __device_info, *struct tagSMgmtObject, unsigned short, unsigned short, unsigned short, *unsigned char, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	s_MgrMakeReAssocResponse: (*struct __device_info, *struct tagSMgmtObject, unsigned short, unsigned short, unsigned short, *unsigned char, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES) => *struct tagSTxMgmtPacket		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * STAvClearAllCounter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvClearAllCounter: (*struct tagSStatCounter) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvClearAllCounter: (*struct tagSStatCounter) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * vMgrDecodeAssocResponse when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeAssocResponse: (*struct tagWLAN_FR_ASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeAssocResponse: (*struct tagWLAN_FR_ASSOCRESP) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * iwctl_siwencodeext when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_siwencodeext: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_siwencodeext: (*struct net_device, *struct iw_request_info, *struct iw_point, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * BSSpSearchBSSList when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSpSearchBSSList: (*void, *unsigned char, *unsigned char, unsigned int) => *struct tagKnownBSS		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSpSearchBSSList: (*void, *unsigned char, *unsigned char, unsigned int) => *struct tagKnownBSS		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * BBvLoopbackOn when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvLoopbackOn: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvLoopbackOn: (*struct __device_info) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * BSSbUpdateToBSSList when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSbUpdateToBSSList: (*void, union tagUQuadWord, unsigned short, unsigned short, unsigned char, signed int, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, *struct tagSERPObject, *struct tagWLAN_IE_RSN, *struct tagWLAN_IE_RSN_EXT, *struct _WLAN_IE_COUNTRY, *struct _WLAN_IE_QUIET, *struct tagKnownBSS, unsigned int, *unsigned char, *void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSbUpdateToBSSList: (*void, union tagUQuadWord, unsigned short, unsigned short, unsigned char, signed int, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, *struct tagSERPObject, *struct tagWLAN_IE_RSN, *struct tagWLAN_IE_RSN_EXT, *struct _WLAN_IE_COUNTRY, *struct _WLAN_IE_QUIET, *struct tagKnownBSS, unsigned int, *unsigned char, *void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * vMgrEncodeBeacon when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrEncodeBeacon: (*struct tagWLAN_FR_BEACON) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrEncodeBeacon: (*struct tagWLAN_FR_BEACON) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * KeybSetKey when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	KeybSetKey: (*struct tagSKeyManagement, *unsigned char, unsigned long, unsigned long, *union tagUQuadWord, *unsigned char, unsigned char, unsigned long, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/key:0:0
	KeybSetKey: (*void, *struct tagSKeyManagement, *unsigned char, unsigned long, unsigned long, *union tagUQuadWord, *unsigned char, unsigned char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/key:0:0
 * STAvUpdateIsrStatCounter when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	STAvUpdateIsrStatCounter: (*struct tagSStatCounter, unsigned long) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/mib:0:0
	STAvUpdateIsrStatCounter: (*struct tagSStatCounter, unsigned char, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/mib:0:0
 * CARDbRadioPowerOn when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbRadioPowerOn: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbRadioPowerOn: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * vMgrDecodeIBSSATIM when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeIBSSATIM: (*struct tagWLAN_FR_IBSSATIM) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeIBSSATIM: (*struct tagWLAN_FR_IBSSATIM) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * vMgrDecodeBeacon when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeBeacon: (*struct tagWLAN_FR_BEACON) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeBeacon: (*struct tagWLAN_FR_BEACON) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * vMgrDecodeReassocRequest when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDecodeReassocRequest: (*struct tagWLAN_FR_REASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/80211mgr:0:0
	vMgrDecodeReassocRequest: (*struct tagWLAN_FR_REASSOCREQ) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/80211mgr:0:0
 * BBvAntennaDiversity when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BBvAntennaDiversity: (*struct __device_info, unsigned char, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/baseband:0:0
	BBvAntennaDiversity: (*struct __device_info, unsigned char, unsigned char) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/baseband:0:0
 * CARDbGetCurrentTSF when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CARDbGetCurrentTSF: (unsigned long, *union tagUQuadWord) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/card:0:0
	CARDbGetCurrentTSF: (*void, *union tagUQuadWord) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/card:0:0
 * vMgrDisassocBeginSta when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	vMgrDisassocBeginSta: (*void, *struct tagSMgmtObject, *unsigned char, unsigned short, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wmgr:0:0
	vMgrDisassocBeginSta: (*void, *struct tagSMgmtObject, *unsigned char, unsigned short, *unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wmgr:0:0
 * rc4_init when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	rc4_init: (*struct {Map()}, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/rc4:0:0
	rc4_init: (*struct {Map()}, *unsigned char, unsigned int) => void		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/rc4:0:0
 * PSbConsiderPowerDown when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	PSbConsiderPowerDown: (*void, signed int, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/power:0:0
	PSbConsiderPowerDown: (*void, signed int, signed int) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/power:0:0
 * iwctl_giwname when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	iwctl_giwname: (*struct net_device, *struct iw_request_info, *char, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/iwctl:0:0
	iwctl_giwname: (*struct net_device, *struct iw_request_info, *char, *char) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/iwctl:0:0
 * BSSbInsertToBSSList when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	BSSbInsertToBSSList: (*void, *unsigned char, union tagUQuadWord, unsigned short, unsigned short, unsigned char, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, *struct tagSERPObject, *struct tagWLAN_IE_RSN, *struct tagWLAN_IE_RSN_EXT, *struct _WLAN_IE_COUNTRY, *struct _WLAN_IE_QUIET, unsigned int, *unsigned char, *void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/bssdb:0:0
	BSSbInsertToBSSList: (*void, *unsigned char, union tagUQuadWord, unsigned short, unsigned short, unsigned char, *struct tagWLAN_IE_SSID, *struct tagWLAN_IE_SUPP_RATES, *struct tagWLAN_IE_SUPP_RATES, *struct tagSERPObject, *struct tagWLAN_IE_RSN, *struct tagWLAN_IE_RSN_EXT, *struct _WLAN_IE_COUNTRY, *struct _WLAN_IE_QUIET, unsigned int, *unsigned char, *void) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/bssdb:0:0
 * CRCdwCrc32 when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	CRCdwCrc32: (*unsigned char, unsigned int, unsigned long) => unsigned long		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/tcrc:0:0
	CRCdwCrc32: (*unsigned char, unsigned int, unsigned long) => unsigned long		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/tcrc:0:0
 * WCTLbIsDuplicate when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_VT6655 | CONFIG_STAGING & CONFIG_VT6655 & !CONFIG_VT6656
	WCTLbIsDuplicate: (*struct tagSCache, *struct tagS802_11Header) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/wctl:0:0
	WCTLbIsDuplicate: (*struct tagSCache, *struct tagS802_11Header) => signed int		if CONFIG_STAGING & CONFIG_VT6656		at l/drivers/staging/vt6656/wctl:0:0
.
```


need to investigate, possibly just name capture of dir.interface:
```
** processing fs/affs **
parsing
8 files
composing
 * affs_free_prealloc when !CONFIG_AFFS_FS
	affs_free_prealloc: (*struct inode) => void		if CONFIG_AFFS_FS		at l/fs/affs/dir:0:0
	affs_free_prealloc: (*struct inode) => void		if CONFIG_AFFS_FS		at l/fs/affs/file:0:0
 * affs_truncate when !CONFIG_AFFS_FS
	affs_truncate: (*struct inode) => void		if CONFIG_AFFS_FS		at l/fs/affs/dir:0:0
	affs_truncate: (*struct inode) => void		if CONFIG_AFFS_FS		at l/fs/affs/file:0:0
 * affs_file_fsync when !CONFIG_AFFS_FS
	affs_file_fsync: (*struct file, *struct dentry, signed int) => signed int		if CONFIG_AFFS_FS		at l/fs/affs/dir:0:0
	affs_file_fsync: (*struct file, *struct dentry, signed int) => signed int		if CONFIG_AFFS_FS		at l/fs/affs/file:0:0
```
also
```
** processing fs/exofs **
parsing
7 files
composing
 * __exofs_wait_obj_created when !CONFIG_EXOFS_FS
	__exofs_wait_obj_created: (*struct exofs_i_info) => signed int		if CONFIG_EXOFS_FS		at l/fs/exofs/dir:0:0
	__exofs_wait_obj_created: (*struct exofs_i_info) => signed int		if CONFIG_EXOFS_FS		at l/fs/exofs/inode:0:0
```

need to investigate:
```
** processing drivers/media/radio/si470x **
parsing3 files
composing
 * si470x_get_register when !CONFIG_VIDEO_DEV | CONFIG_VIDEO_DEV & !CONFIG_RADIO_SI470X | CONFIG_VIDEO_DEV & CONFIG_RADIO_SI470X & !CONFIG_USB_SI470X | CONFIG_VIDEO_DEV & CONFIG_RADIO_SI470X & CONFIG_USB_SI470X & !CONFIG_I2C_SI470X
	si470x_get_register: (*struct si470x_device, signed int) => signed int		if CONFIG_VIDEO_DEV & CONFIG_RADIO_SI470X & CONFIG_I2C_SI470X		at l/drivers/media/radio/si470x/radio-si470x-i2c:0:0
	si470x_get_register: (*struct si470x_device, signed int) => signed int		if CONFIG_VIDEO_DEV & CONFIG_RADIO_SI470X & CONFIG_USB_SI470X		at l/drivers/media/radio/si470x/radio-si470x-usb:0:0
```

```
** processing drivers/staging/comedi/drivers **
parsing119 files
composing
 * v_EepromCs76Read when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_COMEDI | CONFIG_STAGING & CONFIG_COMEDI & !CONFIG_COMEDI_PCI_DRIVERS
	v_EepromCs76Read: (unsigned int, unsigned short, *unsigned short) => void		if CONFIG_STAGING & CONFIG_COMEDI & CONFIG_COMEDI_PCI_DRIVERS		at l/drivers/staging/comedi/drivers/addi_apci_1032:0:0
	v_EepromCs76Read: (unsigned int, unsigned short, *unsigned short) => void		if CONFIG_STAGING & CONFIG_COMEDI & CONFIG_COMEDI_PCI_DRIVERS		at l/drivers/staging/comedi/drivers/addi_apci_1500:0:0
```

```
** processing drivers/isdn/capi **
parsing7 files
composing
 * capi20_get_manufacturer when !CONFIG_ISDN | CONFIG_ISDN & !CONFIG_ISDN_CAPI | CONFIG_ISDN & CONFIG_ISDN_CAPI & !CONFIG_ISDN_CAPI_CAPI20 & !CONFIG_ISDN_CAPI_CAPIDRV
	capi20_get_manufacturer: (unsigned int, unsigned char[]) => unsigned short		if CONFIG_ISDN & CONFIG_ISDN_CAPI & !CONFIG_ISDN_CAPI_CAPI20 & CONFIG_ISDN_CAPI_CAPIDRV | CONFIG_ISDN & CONFIG_ISDN_CAPI & CONFIG_ISDN_CAPI_CAPI20		at l/drivers/isdn/capi/capi:0:0, l/drivers/isdn/capi/capidrv:0:0
	capi20_get_manufacturer: (unsigned int, *unsigned char) => unsigned short		if CONFIG_ISDN & CONFIG_ISDN_CAPI		at l/drivers/isdn/capi/kcapi:0:0
 * capi20_get_serial when !CONFIG_ISDN | CONFIG_ISDN & !CONFIG_ISDN_CAPI | CONFIG_ISDN & CONFIG_ISDN_CAPI & !CONFIG_ISDN_CAPI_CAPI20
	capi20_get_serial: (unsigned int, unsigned char[]) => unsigned short		if CONFIG_ISDN & CONFIG_ISDN_CAPI & CONFIG_ISDN_CAPI_CAPI20		at l/drivers/isdn/capi/capi:0:0
	capi20_get_serial: (unsigned int, *unsigned char) => unsigned short		if CONFIG_ISDN & CONFIG_ISDN_CAPI		at l/drivers/isdn/capi/kcapi:0:0
total composition time: 282
```

```
** processing drivers/staging/rtl8187se **
parsing6 files
composing
 * ieee80211_is_valid_mode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_R8187SE
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_R8187SE		at l/drivers/staging/rtl8187se/r8180_core:0:0
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_R8187SE		at l/drivers/staging/rtl8187se/r8180_dm:0:0
```

```
** processing arch/x86/xen **
parsing11 files
composing
 * xen_init_irq_ops when !CONFIG_XEN
	xen_init_irq_ops: (void) => void		if CONFIG_XEN		at l/arch/x86/xen/enlighten:0:0
	xen_init_irq_ops: () => void		if CONFIG_XEN		at l/arch/x86/xen/irq:0:0
total composition time: 213
```


```
** processing drivers/staging/rtl8192u **
parsing9 files
composing
 * ieee80211_is_valid_mode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_RTL8192U
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_RTL8192U		at l/drivers/staging/rtl8192u/r8180_93cx6:0:0
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_RTL8192U		at l/drivers/staging/rtl8192u/r8190_rtl8256:0:0
```

```
** processing drivers/isdn/hardware/eicon **
parsing29 files
composing
 * DIVA_DIDD_Read when !CONFIG_ISDN | CONFIG_ISDN & !CONFIG_CAPI_EICON | CONFIG_ISDN & CONFIG_CAPI_EICON & !CONFIG_ISDN_DIVAS_DIVACAPI | CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_DIVACAPI & !CONFIG_ISDN_DIVAS
	DIVA_DIDD_Read: (*struct {Map()}, signed int) => void		if CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_DIVACAPI		at l/drivers/isdn/hardware/eicon/capifunc:0:0
	DIVA_DIDD_Read: (*void, signed int) => void		if CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS		at l/drivers/isdn/hardware/eicon/dadapter:0:0
 * DIVA_DIDD_Read when !CONFIG_ISDN | CONFIG_ISDN & !CONFIG_CAPI_EICON | CONFIG_ISDN & CONFIG_CAPI_EICON & !CONFIG_ISDN_DIVAS_DIVACAPI | CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_DIVACAPI & !CONFIG_ISDN_DIVAS
	DIVA_DIDD_Read: (*struct {Map()}, signed int) => void		if CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_DIVACAPI		at l/drivers/isdn/hardware/eicon/capifunc:0:0
	DIVA_DIDD_Read: (*void, signed int) => void		if CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS		at l/drivers/isdn/hardware/eicon/diva_didd:0:0, l/drivers/isdn/hardware/eicon/divasfunc:0:0
 * DIVA_DIDD_Read when !CONFIG_ISDN | CONFIG_ISDN & !CONFIG_CAPI_EICON | CONFIG_ISDN & CONFIG_CAPI_EICON & !CONFIG_ISDN_DIVAS_DIVACAPI | CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_DIVACAPI & !CONFIG_ISDN_DIVAS_MAINT & !CONFIG_ISDN_DIVAS_USERIDI
	DIVA_DIDD_Read: (*struct {Map()}, signed int) => void		if CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_DIVACAPI		at l/drivers/isdn/hardware/eicon/capifunc:0:0
	DIVA_DIDD_Read: (*void, signed int) => void		if CONFIG_ISDN & CONFIG_CAPI_EICON & !CONFIG_ISDN_DIVAS_MAINT & CONFIG_ISDN_DIVAS_USERIDI | CONFIG_ISDN & CONFIG_CAPI_EICON & CONFIG_ISDN_DIVAS_MAINT		at l/drivers/isdn/hardware/eicon/idifunc:0:0, l/drivers/isdn/hardware/eicon/mntfunc:0:0
total composition time: 505
```

```
** processing drivers/acpi **
parsing44 files
composing
 * acpi_unlock_ac_dir when !CONFIG_ACPI | CONFIG_ACPI & !CONFIG_ACPI_AC | CONFIG_ACPI & CONFIG_ACPI_AC & !CONFIG_ACPI_PROCFS_POWER
	acpi_unlock_ac_dir: (*struct proc_dir_entry) => *void		if CONFIG_ACPI & CONFIG_ACPI_AC & CONFIG_ACPI_PROCFS_POWER		at l/drivers/acpi/ac:0:0
	acpi_unlock_ac_dir: (*struct proc_dir_entry) => void		if CONFIG_ACPI & CONFIG_ACPI_PROCFS_POWER		at l/drivers/acpi/cm_sbs:0:0
 * acpi_unlock_battery_dir when !CONFIG_ACPI | CONFIG_ACPI & !CONFIG_ACPI_PROCFS_POWER | CONFIG_ACPI & CONFIG_ACPI_PROCFS_POWER & !CONFIG_ACPI_BATTERY
	acpi_unlock_battery_dir: (*struct proc_dir_entry) => *void		if CONFIG_ACPI & CONFIG_ACPI_PROCFS_POWER & CONFIG_ACPI_BATTERY		at l/drivers/acpi/battery:0:0
	acpi_unlock_battery_dir: (*struct proc_dir_entry) => void		if CONFIG_ACPI & CONFIG_ACPI_PROCFS_POWER		at l/drivers/acpi/cm_sbs:0:0
total composition time: 476
```

```
** processing drivers/staging/pohmelfs **
parsing9 files
composing
 * pin_inotify_watch when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_INOTIFY & !CONFIG_POHMELFS | CONFIG_STAGING & CONFIG_INOTIFY
	pin_inotify_watch: (*struct inotify_watch) => signed int		if CONFIG_STAGING & !CONFIG_INOTIFY & CONFIG_POHMELFS		at l/drivers/staging/pohmelfs/lock:0:0
	pin_inotify_watch: (*struct inotify_watch) => signed int		if CONFIG_STAGING & !CONFIG_INOTIFY & CONFIG_POHMELFS		at l/drivers/staging/pohmelfs/net:0:0
 * unpin_inotify_watch when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_INOTIFY & !CONFIG_POHMELFS | CONFIG_STAGING & CONFIG_INOTIFY
	unpin_inotify_watch: (*struct inotify_watch) => void		if CONFIG_STAGING & !CONFIG_INOTIFY & CONFIG_POHMELFS		at l/drivers/staging/pohmelfs/lock:0:0
	unpin_inotify_watch: (*struct inotify_watch) => void		if CONFIG_STAGING & !CONFIG_INOTIFY & CONFIG_POHMELFS		at l/drivers/staging/pohmelfs/net:0:0
total composition time: 327
```

```
** processing mm **
parsing61 files
composing
 * end_io when !CONFIG_X86_32 & !CONFIG_BLOCK | !CONFIG_X86_32 & CONFIG_BLOCK & !CONFIG_SWAP | CONFIG_X86_32
	end_io: (*struct bio, signed int) => void		if CONFIG_BLOCK & CONFIG_SWAP		at l/mm/page_io:0:0
	end_io: (*struct kiocb, signed long long, signed long, *void) => void		if !CONFIG_X86_32 & CONFIG_BLOCK		at l/mm/readahead:0:0, l/mm/shmem:0:0
 * end_io when !CONFIG_X86_32 | CONFIG_X86_32 & !CONFIG_BLOCK | CONFIG_X86_32 & CONFIG_BLOCK & !CONFIG_SWAP
	end_io: (*struct bio, signed int) => void		if CONFIG_BLOCK & CONFIG_SWAP		at l/mm/page_io:0:0
	end_io: (*struct kiocb, signed long long, signed int, *void) => void		if CONFIG_X86_32 & CONFIG_BLOCK		at l/mm/readahead:0:0, l/mm/shmem:0:0
total composition time: 940
```

```
** processing arch/x86/kernel **
parsing76 files
composing
 * mach_reboot_fixups when !CONFIG_X86_REBOOTFIXUPS
	mach_reboot_fixups: (void) => void		if True		at l/arch/x86/kernel/reboot:0:0
	mach_reboot_fixups: (void) => void		if CONFIG_X86_REBOOTFIXUPS		at l/arch/x86/kernel/reboot_fixups_32:0:0
total composition time: 328
```

```
** processing drivers/staging/rtl8192su **
parsing12 files
composing
 * ieee80211_is_valid_mode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_RTL8192SU
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_RTL8192SU		at l/drivers/staging/rtl8192su/r8180_93cx6:0:0
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_RTL8192SU		at l/drivers/staging/rtl8192su/r8192S_Efuse:0:0
```

```
** processing drivers/mtd/devices **
parsing13 files
composing
 * doc_erase when !CONFIG_MTD | CONFIG_MTD & !CONFIG_MTD_DOC2001 | CONFIG_MTD & CONFIG_MTD_DOC2001 & !CONFIG_MTD_DOC2001PLUS
	doc_erase: (*struct mtd_info, *struct erase_info) => signed int		if CONFIG_MTD & CONFIG_MTD_DOC2001		at l/drivers/mtd/devices/doc2001:0:0
	doc_erase: (*struct mtd_info, *struct erase_info) => signed int		if CONFIG_MTD & CONFIG_MTD_DOC2001PLUS		at l/drivers/mtd/devices/doc2001plus:0:0
total composition time: 199
```

```
** processing drivers/staging/hv **
parsing16 files
composing
 * StorVscInitialize when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_HYPERV | CONFIG_STAGING & CONFIG_HYPERV & !CONFIG_HYPERV_BLOCK | CONFIG_STAGING & CONFIG_HYPERV & CONFIG_HYPERV_BLOCK & !CONFIG_HYPERV_STORAGE
	StorVscInitialize: (*struct hv_driver) => signed int		if CONFIG_STAGING & CONFIG_HYPERV & CONFIG_HYPERV_BLOCK		at l/drivers/staging/hv/BlkVsc:0:0
	StorVscInitialize: (*struct hv_driver) => signed int		if CONFIG_STAGING & CONFIG_HYPERV & CONFIG_HYPERV_STORAGE		at l/drivers/staging/hv/StorVsc:0:0
total composition time: 180
```










confirmed feature model extraction problem
```
** processing drivers/usb/gadget **
parsing19 files
composing
 * usb_find_endpoint when !CONFIG_USB_GADGET | CONFIG_USB_GADGET & !CONFIG_USB_AUDIO | CONFIG_USB_GADGET & CONFIG_USB_AUDIO & !CONFIG_USB_CDC_COMPOSITE
	usb_find_endpoint: (**struct usb_descriptor_header, **struct usb_descriptor_header, *struct usb_endpoint_descriptor) => *struct usb_endpoint_descriptor		if CONFIG_USB_GADGET & CONFIG_USB_AUDIO		at l/drivers/usb/gadget/audio:0:0
	usb_find_endpoint: (**struct usb_descriptor_header, **struct usb_descriptor_header, *struct usb_endpoint_descriptor) => *struct usb_endpoint_descriptor		if CONFIG_USB_GADGET & CONFIG_USB_CDC_COMPOSITE		at l/drivers/usb/gadget/cdc2:0:0
```



## confirmed bugs:

two drivers export the same method (**confirmed**):
```
MlmeThread when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_RT2870 | CONFIG_STAGING & CONFIG_RT2870 & !CONFIG_VT6655
	MlmeThread: (*void) => signed int		if CONFIG_STAGING & CONFIG_RT2870		at l/drivers/staging/rt2870/usb_main_dev:0:0
	MlmeThread: (*void) => signed int		if CONFIG_STAGING & CONFIG_VT6655		at l/drivers/staging/vt6655/device_main:0:0
```


## extern inline (rerun)


```
** processing drivers/staging/rtl8192e **
parsing8 files
composing
 * ieee80211_is_valid_mode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_RTL8192E
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_RTL8192E		at l/drivers/staging/rtl8192e/r8180_93cx6:0:0
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_RTL8192E		at l/drivers/staging/rtl8192e/r8190_rtl8256:0:0
```

```
** processing drivers/staging/rtl8187se/ieee80211 **
parsing11 files
composing
 * ieee80211_is_valid_mode when !CONFIG_STAGING | CONFIG_STAGING & !CONFIG_R8187SE
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_R8187SE		at l/drivers/staging/rtl8187se/ieee80211/dot11d:0:0
	ieee80211_is_valid_mode: (*struct ieee80211_device, signed int) => signed int		if CONFIG_STAGING & CONFIG_R8187SE		at l/drivers/staging/rtl8187se/ieee80211/ieee80211_crypt:0:0
```

## not actual problems:

mismatching types, not a problem in practice
```
** processing drivers/video/sis **
parsing5 files
composing
 * SiS_SetCH70xxANDOR when !CONFIG_FB_SIS
	SiS_SetCH70xxANDOR: (*struct SiS_Private, unsigned short, unsigned char, unsigned short) => void		if CONFIG_FB_SIS		at l/drivers/video/sis/init301:0:0
	SiS_SetCH70xxANDOR: (*struct SiS_Private, unsigned short, unsigned char, unsigned char) => void		if CONFIG_FB_SIS		at l/drivers/video/sis/sis_main:0:0
```


looks like incompatible types, but actually they should be considered compatable, void parameter should be filtered
```
** processing drivers/usb/host **
parsing20 files
composing
 * xhci_register_pci when !CONFIG_PCI | CONFIG_PCI & !CONFIG_USB_FHCI_HCD & !CONFIG_USB_XHCI_HCD | CONFIG_PCI & CONFIG_USB_FHCI_HCD
	xhci_register_pci: (void) => signed int		if CONFIG_PCI & !CONFIG_USB_FHCI_HCD & CONFIG_USB_XHCI_HCD		at l/drivers/usb/host/xhci-hcd:0:0
	xhci_register_pci: () => signed int		if !CONFIG_PCI & CONFIG_USB & !CONFIG_USB_FHCI_HCD & CONFIG_USB_XHCI_HCD | CONFIG_PCI & !CONFIG_USB_FHCI_HCD & CONFIG_USB_XHCI_HCD		at l/drivers/usb/host/xhci-pci:0:0
```