unclear: 

```
//Analyzing acpi_numa_arch_fixup
import not resolved
(!def(CONFIG_ACPI_NUMA)|!def(CONFIG_ACPI))
  exports: 
  imports: 
  * drivers/acpi/numa: (def(CONFIG_ACPI)&def(CONFIG_ACPI_NUMA)) [no export]
```


potenially a real problem:

```
//Analyzing add_mtd_partitions
import not resolved
  exports:
  * drivers/mtd/mtdpart: (def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD))
  imports:
  * drivers/mtd/devices/m25p80: (def(CONFIG_MTD_M25P80)&def(CONFIG_MTD)) [not matched]
  * drivers/mtd/devices/mtd_dataflash: (def(CONFIG_MTD_DATAFLASH)&def(CONFIG_MTD)) [not matched]
  * drivers/mtd/devices/sst25l: (def(CONFIG_MTD_SST25L)&def(CONFIG_MTD)) [not matched]
  * drivers/mtd/maps/gpio-addr-flash: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_GPIO_ADDR))
  * drivers/mtd/maps/netsc520: (def(CONFIG_MTD_NETSC520)&def(CONFIG_MTD))
  * drivers/mtd/maps/physmap: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_PHYSMAP))
  * drivers/mtd/maps/plat-ram: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_PLATRAM))
  * drivers/mtd/maps/sbc_gxx: (def(CONFIG_MTD_SBC_GXX)&def(CONFIG_MTD))
  * drivers/mtd/maps/scx200_docflash: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_SCx200_DOCFLASH))
  * drivers/mtd/maps/ts5500_flash: (def(CONFIG_MTD_TS5500)&def(CONFIG_MTD))
  * drivers/mtd/nand/cafe_nand: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_NAND_CAFE))
  * drivers/mtd/nand/cs553x_nand: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_NAND_CS553X))
  * drivers/mtd/nand/diskonchip: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_NAND_DISKONCHIP))
  * drivers/mtd/nand/nandsim: (def(CONFIG_MTD_NAND_NANDSIM)&def(CONFIG_MTD))
  * drivers/mtd/nand/plat_nand: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_NAND_PLATFORM))
  * drivers/mtd/onenand/generic: (def(CONFIG_MTD)&def(CONFIG_MTD_PARTITIONS)&def(CONFIG_MTD_ONENAND_GENERIC))
  * drivers/mtd/onenand/onenand_sim: (def(CONFIG_MTD_ONENAND_SIM)&def(CONFIG_MTD))
```

probably recognition problem with local variable:
```
//Analyzing af9005_rc_decode
import not resolved
  exports:
  * drivers/media/dvb/dvb-usb/af9005-remote: (def(CONFIG_DVB_USB_AF9005_REMOTE)&def(CONFIG_DVB_CORE))
  imports:
  * drivers/media/dvb/dvb-usb/af9005: (def(CONFIG_DVB_USB_AF9005)&def(CONFIG_DVB_CORE)) [not matched]
```

unclear, something dynamic:
```
//Analyzing alignment_check
import not resolved
  exports:
  imports:
  * arch/x86/kernel/traps: True [no export]
```

extern intern problem: (actually an inline function)
```
//Analyzing add_10bit
```