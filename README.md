# RL78_G15_Test_PowerOnTiming
RL78_G15_Test_PowerOnTiming

update @ 2025/12/31

1. use GPIO:P0.7 and toggle , to measure power on timing 

```c

void bootmark_pulse(unsigned char count)
{
    unsigned char i;

    for (i = 0u; i < count; i++)
    {
        BOOKMARK1 = 1;   /* High */
        /* Simple delay loop: replace with TAU delay if you need accuracy */
        // __nop(); __nop(); __nop(); __nop(); __nop();
        delay_ms(1);

        BOOKMARK1 = 0; /* Low */
        // __nop(); __nop(); __nop(); __nop(); __nop();
        delay_ms(1);
    }
}
```

2. after power on , perform GPIO toggle 

```c
void hardware_init(void)
{
    // const unsigned char indicator[] = "hardware_init";
    BSP_EI();
    R_Config_UART0_Start();         // UART , P03 , P04
    R_Config_TAU0_1_Start();        // TIMER
    R_Config_INTC_INTP0_Start();    // BUTTON , P137 

    bootmark_pulse(8u);
    
```

3. below is timing measurement 

- MCU VDD power on > GPIO toggle (finish peripheral initial ) timing : 1.192ms

- CH1 : GPIO (P0.7)

- CH2 : VDD


![image](https://github.com/released/RL78_G15_Test_PowerOnTiming/blob/main/power_on_timing2.jpg)


![image](https://github.com/released/RL78_G15_Test_PowerOnTiming/blob/main/power_on_timing.jpg)

