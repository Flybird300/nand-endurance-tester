# nand-endurance-tester 
Micron NAND gate

-----

Links

STM32F411xC/E Black Pill Reference Manual 
https://www.st.com/resource/ja/reference_manual/dm00119316.pdf

STM32F411xC/E Data sheet
https://www.st.com/en/microcontrollers-microprocessors/stm32f411ce.html

-----


-Configuring the MCU:

<img width="480" height="493" alt="image" src="https://github.com/user-attachments/assets/8753fdfa-cead-443f-b487-2d6306274b23" />

-Set up SPI1 on pins PA4-PA7
  - PA4 acted as CS (Chip select)
  - PA5 acted as SCK (labeled NAND_CS)
  - PA6 acted as MSIO
  - PA7 acted as MOSI

-Set up USART1 on pins PA9-10 to connect via a 3.3V USB-to-UART Adapter to a serial terminal for debuging purposes
  - PA9 acted as TX
  - PA10 acted as RX





-----
Configured the system clock to the external HSE at 100MHz (Max), feeding into APB2 which is where SPI1 is located 

<img width="480" height="426" alt="image" src="https://github.com/user-attachments/assets/7c3d1fe1-2660-45cb-aa53-1e3ab64975ce" />


I then set the SPI peripheral prescaler to 16 (SCK = 100/16 = 6.25MHz) initially to analyze the signal using a logic analyzer :

<img width="480" height="62" alt="image" src="https://github.com/user-attachments/assets/4de8df85-1cb9-4392-92a2-a52921b46602" />

Later, using a prescaling factor of 4 (SCK = 25 MHz).

Setup: 25Mhz - > PLL -> 100 Mhz SYS clock -> Feeds into APB2 with no prescaler -> SPI peripheral prescaler 16 (6.25Mhz) -> SCK
<img width="800" height="383" alt="image" src="https://github.com/user-attachments/assets/d416142d-1388-4a3f-a823-329bb1e39fe3" />

