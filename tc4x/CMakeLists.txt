zephyr_include_directories(pinctrl/)

if(CONFIG_SOC_TC4Dx)
  zephyr_include_directories(Sfr/TC4Dx/)
endif()
