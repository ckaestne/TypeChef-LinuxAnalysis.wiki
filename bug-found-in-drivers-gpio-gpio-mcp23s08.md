several problems in drivers/gpio/gpio-mcp23s08.c

under condition `((def(CONFIG_GPIOLIB)&!def(CONFIG_IRQ_DOMAIN))|(!def(CONFIG_GPIOLIB)&(!def(CONFIG_IRQ_DOMAIN)|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))))` and more specific conditions for other problems in the same file

TypeChef reports:

     - I [((def(CONFIG_PROFILE_ALL_BRANCHES)&def(CONFIG_TRACE_BRANCH_PROFILING)&!def(CONFIG_IRQ_DOMAIN)&def(CONFIG_GPIOLIB))|(!def(CONFIG_GPIOLIB)&((def(CONFIG_PROFILE_ALL_BRANCHES)&def(CONFIG_TRACE_BRANCH_PROFILING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)&!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_PROFILE_ALL_BRANCHES)&def(CONFIG_TRACE_BRANCH_PROFILING)&!def(CONFIG_IRQ_DOMAIN)))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331414:15--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331414:32
	irq_find_mapping undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [((!def(CONFIG_IRQ_DOMAIN)&(!def(CONFIG_PROFILE_ALL_BRANCHES)|!def(CONFIG_TRACE_BRANCH_PROFILING))&def(CONFIG_GPIOLIB))|(!def(CONFIG_GPIOLIB)&((def(CONFIG_IRQ_DOMAIN)&((!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)&!def(CONFIG_TRACE_BRANCH_PROFILING)&def(CONFIG_PROFILE_ALL_BRANCHES))|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)&!def(CONFIG_PROFILE_ALL_BRANCHES))))|(!def(CONFIG_IRQ_DOMAIN)&(!def(CONFIG_PROFILE_ALL_BRANCHES)|!def(CONFIG_TRACE_BRANCH_PROFILING))))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331414:15--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331414:32
	irq_find_mapping undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [((def(CONFIG_GPIOLIB)&!def(CONFIG_IRQ_DOMAIN))|(!def(CONFIG_GPIOLIB)&(!def(CONFIG_IRQ_DOMAIN)|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331426:8--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331426:25
	irq_find_mapping undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [((def(CONFIG_GPIOLIB)&!def(CONFIG_IRQ_DOMAIN))|(!def(CONFIG_GPIOLIB)&(!def(CONFIG_IRQ_DOMAIN)|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331575:19--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331575:41
	irq_domain_add_linear undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [(!def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331576:7--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331576:29
	irq_domain_simple_ops undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [((def(CONFIG_GPIOLIB)&!def(CONFIG_IRQ_DOMAIN))|(!def(CONFIG_GPIOLIB)&(!def(CONFIG_IRQ_DOMAIN)|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331608:8--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331608:27
	irq_create_mapping undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [((def(CONFIG_GPIOLIB)&!def(CONFIG_IRQ_DOMAIN))|(!def(CONFIG_GPIOLIB)&(!def(CONFIG_IRQ_DOMAIN)|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331631:8--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331631:25
	irq_find_mapping undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))
      - I [((def(CONFIG_GPIOLIB)&!def(CONFIG_IRQ_DOMAIN))|(!def(CONFIG_GPIOLIB)&(!def(CONFIG_IRQ_DOMAIN)|(!def(CONFIG_VIRT_CPU_ACCOUNTING)&def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)))))] /usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331644:1--/usr0/home/ckaestne/TypeChef/linux/master/linux/drivers/gpio/gpio-mcp23s08.pi:331644:19
	irq_domain_remove undeclared (only under condition ((def(CONFIG_GPIOLIB)&def(CONFIG_IRQ_DOMAIN))|(def(CONFIG_IRQ_DOMAIN)&(def(CONFIG_VIRT_CPU_ACCOUNTING)|!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN))&!def(CONFIG_GPIOLIB))))


Confirmed:

    drivers/gpio/gpio-mcp23s08.c: In function ‘mcp23s08_irq’:
    drivers/gpio/gpio-mcp23s08.c:369:4: error: implicit declaration of function ‘irq_find_mapping’ [-Werror=implicit-function-declaration]
    drivers/gpio/gpio-mcp23s08.c: In function ‘mcp23s08_irq_setup’:
    drivers/gpio/gpio-mcp23s08.c:482:2: error: implicit declaration of function ‘irq_domain_add_linear’ [-Werror=implicit-function-declaration]
    drivers/gpio/gpio-mcp23s08.c:483:8: error: ‘irq_domain_simple_ops’ undeclared (first use in this function)
    drivers/gpio/gpio-mcp23s08.c:483:8: note: each undeclared identifier is reported only once for each function it appears in
    drivers/gpio/gpio-mcp23s08.c:499:3: error: implicit declaration of function ‘irq_create_mapping’ [-Werror=implicit-function-declaration]
    drivers/gpio/gpio-mcp23s08.c: In function ‘mcp23s08_irq_teardown’:
    drivers/gpio/gpio-mcp23s08.c:525:2: error: implicit declaration of function ‘irq_domain_remove’ [-Werror=implicit-function-declaration]


with configuration: `!CONFIG_VIRT_CPU_ACCOUNTING && !CONFIG_VIRT_CPU_ACCOUNTING_GEN && !CONFIG_IRQ_DOMAIN && CONFIG_TRACE_BRANCH_PROFILING && CONFIG_PROFILE_ALL_BRANCHES && CONFIG_GPIO_MCP23S08_MODULE`