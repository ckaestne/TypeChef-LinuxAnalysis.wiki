unclear: 

```
//Analyzing acpi_numa_arch_fixup
import not resolved
(!def(CONFIG_ACPI_NUMA)|!def(CONFIG_ACPI))
  exports: 
  imports: 
  * drivers/acpi/numa: (def(CONFIG_ACPI)&def(CONFIG_ACPI_NUMA)) [no export]
```