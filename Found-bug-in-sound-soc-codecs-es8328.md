struct regmap_config only defined when REGMAP is enabled, but can be compiled without:

bug condition:

>  ((def(CONFIG_VIRT_CPU_ACCOUNTING)&((def(CONFIG_SND_SOC_ES8328_MODULE)&((!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND_MODULE))|(!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND)&!def(CONFIG_SND_MODULE))))|(def(CONFIG_SND_SOC_ES8328)&((!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND_MODULE))|(!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND)&!def(CONFIG_SND_MODULE)))&!def(CONFIG_SND_SOC_ES8328_MODULE))))|(!def(CONFIG_VIRT_CPU_ACCOUNTING_GEN)&((def(CONFIG_SND_SOC_ES8328_MODULE)&((!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND_MODULE))|(!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND)&!def(CONFIG_SND_MODULE))))|(def(CONFIG_SND_SOC_ES8328)&((!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND_MODULE))|(!def(CONFIG_REGMAP)&(def(CONFIG_SND_SOC_MODULE)|def(CONFIG_SND_SOC))&def(CONFIG_SND)&!def(CONFIG_SND_MODULE)))&!def(CONFIG_SND_SOC_ES8328_MODULE)))&!def(CONFIG_VIRT_CPU_ACCOUNTING)))
    

compiler output

    > sound/soc/codecs/es8328.c:698:14: error: variable ‘es8328_regmap_config’ has initializer but incomplete type
    > sound/soc/codecs/es8328.c:699:2: error: unknown field ‘reg_bits’ specified in initializer
    > sound/soc/codecs/es8328.c:699:2: warning: excess elements in struct initializer [enabled by default]
    > sound/soc/codecs/es8328.c:699:2: warning: (near initialization for ‘es8328_regmap_config’) [enabled by default]
    > sound/soc/codecs/es8328.c:700:2: error: unknown field ‘val_bits’ specified in initializer
    > sound/soc/codecs/es8328.c:700:2: warning: excess elements in struct initializer [enabled by default]
    > sound/soc/codecs/es8328.c:700:2: warning: (near initialization for ‘es8328_regmap_config’) [enabled by default]
    > sound/soc/codecs/es8328.c:701:2: error: unknown field ‘max_register’ specified in initializer
    > sound/soc/codecs/es8328.c:701:2: warning: excess elements in struct initializer [enabled by default]
    > sound/soc/codecs/es8328.c:701:2: warning: (near initialization for ‘es8328_regmap_config’) [enabled by default]
    > sound/soc/codecs/es8328.c:702:2: error: unknown field ‘cache_type’ specified in initializer
    > sound/soc/codecs/es8328.c:702:2: warning: excess elements in struct initializer [enabled by default]
    > sound/soc/codecs/es8328.c:702:2: warning: (near initialization for ‘es8328_regmap_config’) [enabled by default]


detected in commit 0429fbc0bdc297d64188483ba029a23773ae07b0, not triangulated yet