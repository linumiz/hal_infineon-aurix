zephyr_include_directories(pinctrl/)

if(CONFIG_SOC_TC33x)
  zephyr_include_directories(Sfr/TC33x/)
endif()

if(CONFIG_SOC_TC33xED)
  zephyr_include_directories(Sfr/TC33xED/)
endif()

if(CONFIG_SOC_TC35x)
  zephyr_include_directories(Sfr/TC35x/)
endif()

if(CONFIG_SOC_TC36x)
  zephyr_include_directories(Sfr/TC36x/)
endif()

if(CONFIG_SOC_TC37x)
  zephyr_include_directories(Sfr/TC37x/)
endif()

if(CONFIG_SOC_TC37xED)
  zephyr_include_directories(Sfr/TC37xED/)
endif()

if(CONFIG_SOC_TC38EVOx)
  zephyr_include_directories(Sfr/TC38EVOx/)
endif()

if(CONFIG_SOC_TC38x)
  zephyr_include_directories(Sfr/TC38x/)
endif()

if(CONFIG_SOC_TC39xB)
  zephyr_include_directories(Sfr/TC39xB/)
endif()



