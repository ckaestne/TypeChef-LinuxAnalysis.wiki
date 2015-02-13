file `drivers/i2c/algos/i2c-algo-bit.c`

under condition `(!def(CONFIG_I2C)&((!def(CONFIG_I2C_MODULE)&(def(CONFIG_I2C_ALGOBIT_MODULE)|def(CONFIG_I2C_ALGOBIT))&def(CONFIG_VIRT_CPU_ACCOUNTING))|(!def(CONFIG_I2C_MODULE)&(def(CONFIG_I2C_ALGOBIT_MODULE)|def(CONFIG_I2C_ALGOBIT))&!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)&!def(CONFIG_VIRT_CPU_ACCOUNTING))))
`

error:

    drivers/i2c/algos/i2c-algo-bit.c: In function ‘i2c_bit_add_bus’:
    drivers/i2c/algos/i2c-algo-bit.c:658:33: error: ‘i2c_add_adapter’ undeclared (first use in this function)
    drivers/i2c/algos/i2c-algo-bit.c:658:33: note: each undeclared identifier is reported only once for each function it appears in
    drivers/i2c/algos/i2c-algo-bit.c: In function ‘i2c_bit_add_numbered_bus’:
    drivers/i2c/algos/i2c-algo-bit.c:664:33: error: ‘i2c_add_numbered_adapter’ undeclared (first use in  this   function)
    drivers/i2c/algos/i2c-algo-bit.c:665:1: warning: control reaches end of non-void function [-Wreturn-type]
    drivers/i2c/algos/i2c-algo-bit.c: In function ‘i2c_bit_add_bus’:
    drivers/i2c/algos/i2c-algo-bit.c:659:1: warning: control reaches end of non-void function [-Wreturn-type]
    make[1]: *** [drivers/i2c/algos/i2c-algo-bit.o] Error 1
    make: *** [drivers/i2c/algos/i2c-algo-bit.o] Error 2



This depends on rather unexpected dependencies in kconfig, where CONFIG_I2C_ALGOBIT seems to depend on CONFIG_I2C but does not actually (it's at least possible to set CONFIG_I2C_ALGOBIT to m and CONFIG_I2C to n)

