method used (as pointer) but never defined within the kernel. can see method in symbol table (U), but cannot produce any compiler/linker errors

```
//Analyzing aac_command_thread
import not resolved
(!def(CONFIG_SCSI_AACRAID)|!def(CONFIG_SCSI))
  exports: 
  imports: 
  * drivers/scsi/aacraid/commctrl: (def(CONFIG_SCSI_AACRAID)&def(CONFIG_SCSI)) [no export]
```

