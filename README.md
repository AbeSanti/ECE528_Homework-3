# ECE528_Homework-3
## Section I: Review Questions

**1. The MSP432 uses the eUSCI_A modules for UART communication. Describe the function of the following registers: UCAxBRW (Baud Rate Control Word), UCAxMCTLW (Modulation Control Word), UCAxCTLW0 (Control Word 0), UCAxRXBUF (Receive Buffer), UCAxTXBUF (Transmit Buffer).**

    UCAxBRW (Baud Rate Control Word): Sets baud rate using the formula for N: N =  Clock Frequency / Baud Rate
    UCAxMCTLW (Modulation Control Word): Controls the baud rate modulation
    UCAxCTLW0 (Control Word 0): UART mode, clock source, data length, parity, etc
    UCAxRXBUF (Receive Buffer): Receive data buffer which receives the UART data
    UCAxTXBUF (Transmit Buffer): Holds data that will be transmited

**2. What is the purpose of the UCAxSTATW status register in the UART module? Which bits indicate the following? Whether the UART module is currently transmitting, Whether a framing, parity, or overrun error has occured, Whether the RX buffer contains unread data.**

    The purpose of the UCAxSTATW is to track the status of the UART.
    UART module is currently transmitting: bit 0
    Framing, parity, or overrun error: bits 6,5,4
    RX buffer contains untead data: bit 1

**3. Assume that the eUSCI_A3 module is using SMCLK as its clock source, which has a frequency of 12 MHz. Calculate the value that is needed to be written to the UCAxBRW register to configure the eUXCI_A3 module for 115200 baud.**

    UCAxBRW=freq/baud rate
    (12*10^6)/115200=104.167
    oversampling (UCOS16=1)
    104.167/16=6

**4a. Write a function named UART2_Int that configures the eUSCI_A2 module for the following settings. Baud Rate: 115200, Data Length: 8 bits, Parity: None, Stop Bits: 1, Bit Order Most Significant Bit (MSB) First, Clock Source: SMCLK (12 MHz), Pins: P3.2 (UCA2TXD) and P3.3 (UCA2RXD).**

    void UART2_Int(void)
    {
        eUSCI_A2->CTLW0 = 0x2081;
        P3->SEL0 |= 0x0C;
        P3->SEL1 &= ~(0x0C);
        eUSCI_A2->BRW = 104;
        eUSCI_A2->MCTLW = 0;
        eUSCI_A2->CTLW0 &= ~(0x0001);
        eUSCI_A2->IE &= ~(0x000F);
    }

**4b. Suppose that you have a main program that is transmitting data using the eUSCI_A2 module given the configuration in part(a). Draw the waveform for the UART TX data line if the main program is transmitting two bytes: 0xF1 followed by 0x55. Clearly label the start bits, data bits, and stop bits. Assume that there is a 50 ms delay between the two bytes.**
    <img width="2283" height="782" alt="IMG_3343" src="https://github.com/user-attachments/assets/583e419c-9406-4f25-a9d0-f8864fb7c8f0" />


**5. What is the function of the eUSCI_B module? How does SPI communication differ from UART communication in terms of: Synchronization, Clocking, Signaling, Data Framing.**
    
    The eUSCI_B module contols SPI and UART.
    SPI is Synchronous, for clocking uses SCLK, for signaling uses SCLK MOSI MISO & CS, does not use data framing.
    UART is Asynchronous, for clocking uses baud rate, for signaling uses TX & RX, for data framing uses start stop & parity bits.

**6a. Explain the role of the following SPI signals: SCLK, CS, MISO, MOSI.**
    
    SCLK: Is a synchronous clock signal between the master and slave
    CS: Selects which slave the master will communicate with
    MISO: Data from Slave to Master
    MOSI: Data from Master to Slave

**6b. What happens if multiple SPI peripheral devices have their CS line asserted simultaneously on the MSP432?**
    
    If multiple SPI devices have their CS line asserted simultaneously the transmited data by multiple slave devices will conflict.

**7a. Briefly describe the function of the UCBxCTLW0 (Control Word 0) register from the eUSCI_B module.**
    
    The UCBxCTLW0 register configures the SPI and I2C communication methods. It configures synchronous/asynchronous modes, clock, bit order, addressing mode, transmit/receive, etc.

**7b. which bits need to be cleared or set in the UCBxCTLW0 register to configure the SPI mode used by the eUSCI_B module? Provide a description of each bit.**  
    
    UCSYNC Bit 8: set to 1 to enable SPI    
    UCMODEx Bit 10,9: 00, 01, or 10 to select SPI mode    
    UCMST Bit 11: select Master (1) or Slave (0)    
    UCCKPH Bit 15: set clock phase    
    UCCKPL Bit 14: set clock polarity    
    UCMSB Bit 13: select Bit order MSB (1) or LSB (0)
    UC7BIT Bit 12: select 7-bit (1) or 8-bit (0) characters

**7c. Which field in the UCBxCTLW0 register selects the clock source used by the eUSCI_B module? Provide the values used and the corresponding clock sources.**
    
    UCSSELx Bit 7,6: selects the clock source, reserved (00), ACLK Auxiliary Clock (01), SMCLK Subsystem Master Clock (10,11).

**8a. Write a function named EUSCI_B0_SPI_Init that configures the eUSCI_B0 module for SPI communication with the following settings. SPI Mode: 0, Data Length: 8 bits, Bit Order: Most Significant Bit (MSB) First, Clock Source: SMCLK (12 MHz), SPI Clock Frequency: 1 MHz, SPI format: 3-wire SPI, SPI Pins: P1.5 SCLK (UCB0CLK), P1.6 MOSI (UCB0SIMO), P1.7 MISO (UCB0SOMI), P9.0 Active Low Chip Select (GPIO).**

    void EUSCI_B0_SPI_Init(void)
    {
        EUSCI_B0->CTLW0 = 0xA981;
        EUSCI_B0->BRW = 12;
        P1->SEL0 |= 0xE0;
        P1->SEL1 &= ~(0xE0);
        P9->SEL0 &= ~(0x01);
        P9->SEL1 &= ~(0x01);
        P9->DIR |= 0x01;
        P9->OUT |= 0x01;
        EUSCI_B0->CTLW0 &= ~EUSCI_B_CTLW0_SWRST;
        EUSCI_B0->IE &= ~(EUSCI_BIE_RXIE | EUSCI_B_IE_TXIE);
    }

**8b. If a main program transmits one byte with a value of 0x57, draw the waveforms for: Chip Select (Active Low), SCLK, MOSI.**
    <img width="2258" height="724" alt="IMG_3345" src="https://github.com/user-attachments/assets/01ca97e4-7bd9-4291-bfe6-301ae8dec0fd" />

    
