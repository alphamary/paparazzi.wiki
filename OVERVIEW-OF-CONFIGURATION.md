# Low Level Direct coding
Data logger :

to record data into an SD card (onboard)
	Paparazzi "PPRZ" standard message for direct serial connection

		PPRZ-message: ABCxxxxxxxDE
		    A PPRZ_STX (0x99)
		    B LENGTH (A->E)
		    C PPRZ_DATA
		      0 SENDER_ID
		      1 MSG_ID
		      2 MSG_PAYLOAD
		      . DATA (messages.xml)
		    D PPRZ_CHECKSUM_A (sum[B->C])
		    E PPRZ_CHECKSUM_B (sum[ck_a])

paparazzi/sw/airborne/modules/loggers/sdlogger_spi_direct.c


to transmit data from paparazzi through UART

	 -paparazzi/sw/airborne/modules/loggers/logger_uart.c     this code have imported library imu.c and uart.c to get needed data and to transmit byte wise.

	 -paparazzi/sw/airborne/modules/loggers/logger_uart.h

	 -paparazzi/conf/modules/logger_uart.xml  				  to configure the logger_uart


Integrate with paparazzi system

- dl_protocol.h            by using its functions and same signature  
   
- paparazzi/sw/airborne/subsystems/datalink/pprzlog_transport.c   to transport loggers




## Serial Communication Using UART:

Pin 4 = GND   
Pin 3 = Rx    
Pin 2 = Tx    
Pin 1 = Vcc

-Odroid C0 and Lisa mx 2.1 are 3.3 V compatible for serial communication.  
-Odroid C0 consist of 40 GPIO pins.    
-In order to establish a serial communication, Tx and Rx pin of both devices must be twisted. 