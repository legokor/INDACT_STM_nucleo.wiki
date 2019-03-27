#### Típus: STM32F334R8T6
* Datasheet: https://www.st.com/content/ccc/resource/technical/document/user_manual/98/2e/fa/4b/e0/82/43/b7/DM00105823.pdf/files/DM00105823.pdf/jcr:content/translations/en.DM00105823.pdf

#### Hőmérsékletszenzor: Aosong DHT11
* Datasheet: https://www.mouser.com/ds/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf

UART kommunikáció példa:
https://simonmartin.ch/resources/stm32/dl/STM32%20Tutorial%2003%20-%20UART%20Communication%20using%20HAL%20(and%20FreeRTOS).pdf

Ha „Failed download Cortex M4” akkor: flash, configure flash tools, utilities, settings, és ott hozzá kell adni

GPIO_Output : PC8-as port (jobb-felső sarok)
* T_sensor_DATA

### LED-es gyakorló kódok
* Led nem világít amíg le van nyomva a gomb: 

`
while (1)
  {
	if(HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin))
		HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
	else
		HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
  }
`
* Led vált gombnyomásra:

`
int buffer =0;
int temp;
  while (1)
  {
	//HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
		temp = HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);
	if(temp ==1 && buffer ==0)
		HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
	buffer = temp;
  }
}
`