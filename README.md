# Middlewares_FreeRTOS-SEGGER
Colocar a pasta Third_Party junto no mesmo diretório de Core, Debug, Drivers.
Colocar o arquivo FreeRTOSConfig.h no mesmo diretório do main.h
após isso dentro da plataforma do STM32CubeIDE clicar com o botão direito em Refresh para os arquivos aparecem, assim que aparecerem clique com o botão direito na pasta ThirdParty vá em properties, depois em C/C++ Build e certifique-se que a caixa que diz "Exclude resource from build" NÃO está marcada.

em Core/Src/stm32xxxx_it.c comente as funções SVC_Handler, PendSV_Handler e SysTick_Handler
em Core/Src/stm32xxxx_hal_msp.c dentro de /* USER CODE BEGIN MspInit 1 */ acrescente a seguinte linha: NVIC_SetPriorityGrouping( 0 );

ajuste os valores presentes em FreeRTOSConfig.h, SEGGER_RTT_Conf.h e SEGGER_SYSVIEW_Config_FreeRTOS.c de acordo com as necessidades do projeto e capacidades do microcontrolador.

Clique com o botão direito no projeto, vá para C/C++ Build, vá em settings e MCU/MPU GCC Compiler, vá em include paths e adicione os seguintes: Third_Party/FreeRTOS/Source/include, /Third_Party/FreeRTOS/Source/portable/GCC/ARM_CM3, /Third_Party/SEGGER/Config, /Third_Party/SEGGER/OS e /Third_Party/SEGGER/SEGGER, por fim, vá em MCU/MPU GCC Assember, e então em include paths e inclua /Third_Party/SEGGER/Config
