---
title: Microcontroller Code
---

**Arya Padiyar | Team 102 | Board B: Cap / Lid Sensing | Firmware v3 (final)**

## Overview

This is the final Board B firmware. It runs on the PIC18F57Q43 Curiosity Nano plugged into my Board B PCB, built in MPLAB X IDE with XC8 and programmed over USB through the Nano's on-board debugger. It is written directly against the PIC registers (no MCC), so every pin and peripheral setting is visible in `main.c`.

Every pin and signal in the code matches the [block diagram](../01-Block-Diagram/Block-Diagram.md) and the [schematic](../04-Schematic/schematic.md) pin table, including the J1 ribbon pinout to the hub.

**Download:** [final MPLAB X project, firmware v3 (.zip)](AryaPadiyar_BoardB_Firmware_v3.zip) · earlier hardware-verification version: [v1 (.zip)](AryaPadiyar_BoardB_Firmware.zip)

## What changed since the hardware-verification firmware

| Change | Why |
|---|---|
| Uses the debug button SW1 (RD3): a press re-sends `LID:x` and `FAULT:x` to the hub | SW1 is on the block diagram but v1 ignored it. If SW1 reads pressed for more than 3 s (as it did on my board, where it is rotated on its footprint) it is treated as stuck and ignored until released |
| Reads UART1 RX from the hub (RC3, J1 pin 4): `?` asks Board B for its status | UART_RX is on the block diagram but v1 never read it |
| D4 blinks at 4 Hz while DOSE_READY is high and the cap is still closed | Tells the user to open the cap when the hub says a dose is due (added with Taylor for the hub integration) |
| D4 strobes at 10 Hz on any fault | The fault is visible on the board without a serial terminal |
| New fault: ADC stuck at the 3.3 V rail for 5 s | The block diagram lists this case; it catches a shorted sensor or a failed op-amp stage |
| Weak pull-up on UART1 RX | Keeps the line idle (high) when the ribbon is unplugged so noise is not read as data |
| Buffered UART output | Serial messages are queued and sent one byte per 1 ms loop, so printing never stalls the loop and the heartbeat stays at exactly 1 Hz |
| `BENCH_BYPASS` build option (default 0) | During integration the op-amp stage was temporarily bypassed. Setting this to 1 builds the version used with that rework; 0 builds for the board as designed, which is how it is now |

## Pin configuration

| Pin | Direction | Signal | Ribbon J1 pin |
|---|---|---|---|
| RA0 (ANA0) | Analog in | ADC_IN: buffered, filtered light level | — |
| RB0 | In | CMP_OUT: LM393 output (1 = cap open) | — |
| RD3 | In | BTN_DBG: debug button SW1 | — |
| RD0 | In | DOSE_READY from hub | 1 |
| RD1 | Out | LID_OPEN to hub | 2 |
| RD2 | Out | LID_FAULT to hub | 3 |
| RC3 | UART1 RX (weak pull-up) | UART_RX from hub | 4 |
| RD4 | Out | HEARTBEAT_B to hub | 5 |
| — | — | spare | 6 |
| RC2 | UART1 TX | UART_TX to hub | 7 |
| RC5 | Out | D4 red lid status LED | — |
| RF2 | Out | D3 yellow heartbeat LED | — |
| RF3 | Out | Nano LED0 (active low), mirrors D4 | — |
| RF0 / RF1 | UART3 TX / RX | Nano USB serial (debug output) | — |
| GND | — | Ground | 8 |

Clock: internal HFINTOSC at 64 MHz. ADC: 12-bit, FRC clock, VDD (3.3 V) reference, right-justified. UART1 and UART3: 9600 baud, 8-N-1.

## How it works

1. **Self test:** at power-up D3, D4 and LED0 light together for 1 second.
2. **Every 10 ms** the ADC reads the light level on RA0. The cap is called open above 650 mV and closed below 500 mV (hysteresis), confirmed over 20 ms. These thresholds bracket the LM393's trip point (about 0.64 V at the ADC after the ×1.33 gain stage).
3. **LID_FAULT** goes high if the LM393 output (RB0) disagrees with the ADC for more than 1 s, if the reading is about 0 V for 100 ms (photoresistor unplugged), or if it sits at the 3.3 V rail for 5 s.
4. **Outputs:** LID_OPEN follows the cap. D3 and HEARTBEAT_B toggle at 1 Hz. D4 strobes at 10 Hz on a fault, is solid on while the cap is open, blinks at 4 Hz while a dose is due and the cap is still closed, and is off otherwise.
5. **Hub messages:** `LID:0/1` and `FAULT:0/1` are sent on UART1 whenever they change, when the hub sends `?`, and when SW1 is pressed.
6. **Debug:** a status line is printed over the Nano's USB serial port every 0.5 s (MPLAB Data Visualizer, 9600 baud):

```
light=<mV> mV lid=OPEN|CLOSED cmp=<0|1> fault=<0|1> dose=<0|1> btn=<0|1> rx=<0|1>
```

## Source code (main.c)

```c
/*
 * Board B - Cap / Lid Sensing   |   Team 102, EGR 304   |   Arya Padiyar
 * PIC18F57Q43 Curiosity Nano, MPLAB X + XC8 (no MCC)
 * Firmware v3 - matches the Board B block diagram (Rev 3/4) and schematic Rev 4A
 *
 * Signal path (block diagram, top row):
 *   light -> photoresistor R18 / R19 divider (LDR_OUT)
 *         -> MCP6004 gain about VREF -> 15.9 Hz low-pass -> buffer -> RA0 (ADC)
 *         -> LM393 comparator (with hysteresis)            -> RB0 (digital)
 *
 * Pins (block diagram + schematic pin table):
 *   RA0  in   ADC_IN       buffered, filtered light level (U2B)
 *   RB0  in   CMP_OUT      LM393 output, 10k pull-up, 1 = cap open
 *   RD3  in   BTN_DBG      debug button SW1, 10k pull-up, 0 = pressed
 *   RC5  out  LED_LID      red lid status LED D4
 *   RF2  out  LED_DBG      yellow heartbeat LED D3
 *   J1 ribbon to hub J2:
 *   RD0  in   DOSE_READY   J1 pin 1  (hub -> B)
 *   RD1  out  LID_OPEN     J1 pin 2  (B -> hub)
 *   RD2  out  LID_FAULT    J1 pin 3  (B -> hub)
 *   RC3  in   UART_RX      J1 pin 4  (UART1 RX, hub -> B)
 *   RD4  out  HEARTBEAT_B  J1 pin 5  (B -> hub)
 *   --        spare        J1 pin 6
 *   RC2  out  UART_TX      J1 pin 7  (UART1 TX, B -> hub)
 *   GND                    J1 pin 8
 *   Nano-only debug (not on the block diagram, on the Nano itself):
 *   RF0/RF1   UART3 TX/RX  Nano USB virtual COM port, 9600 8-N-1
 *   RF3  out  Nano LED0    (active low) mirrors D4
 *
 * Behaviour:
 *   Power-up self test: D3 + D4 + LED0 on together for 1 s.
 *   D3 + HEARTBEAT_B: 1 Hz heartbeat (0.5 s on / 0.5 s off).
 *   Lid state: ADC on RA0 with hysteresis (open > 650 mV, closed < 500 mV),
 *              confirmed over 20 ms.
 *   LID_OPEN (pin 2) high while the cap is open.
 *   LID_FAULT (pin 3) high if any of:
 *      - comparator (RB0) disagrees with the ADC for > 1 s
 *      - ADC ~0 V for 100 ms  (photoresistor unplugged / open)
 *      - ADC stuck at the 3.3 V rail for 5 s (shorted sensor / op-amp fault)
 *   D4 (red): 10 Hz strobe = fault
 *             solid on     = cap open
 *             4 Hz blink   = hub says a dose is due (DOSE_READY) and the
 *                            cap is still closed: "open the lid"
 *             off          = cap closed, nothing due
 *   UART1 to hub (pin 7): "LID:0/1" and "FAULT:0/1" on every change.
 *   UART1 from hub (pin 4): '?' -> board replies with LID and FAULT.
 *   SW1 press: re-sends LID and FAULT to the hub and prints a status line.
 *              If SW1 reads pressed for > 3 s (e.g. rotated on its
 *              footprint) it is treated as stuck and ignored until released.
 *   Debug: status line over the Nano USB serial every 0.5 s.
 *
 * UART output is buffered (ring buffers drained every 1 ms), so printing
 * never stalls the 1 ms loop and the heartbeat stays at exactly 1 Hz.
 *
 * BENCH_BYPASS: set to 1 ONLY for the reworked bench board (op-amp stage
 * bypassed, photoresistor fed from RD5/RF3, JP3 removed). It uses the
 * raw-divider 1500 mV threshold with inverted polarity, turns off the
 * comparator cross-check and drives RD5/RF3 high as the LDR supply.
 * Leave it 0 for the board as drawn in the block diagram.
 */

#pragma config FEXTOSC = OFF, RSTOSC = HFINTOSC_64MHZ
#pragma config CLKOUTEN = OFF, PR1WAY = OFF, CSWEN = ON, FCMEN = OFF
#pragma config MCLRE = EXTMCLR, PWRTS = PWRT_OFF, MVECEN = OFF, IVT1WAY = OFF
#pragma config LPBOREN = OFF, BOREN = SBORDIS, BORV = VBOR_1P9, ZCD = OFF
#pragma config PPS1WAY = OFF, STVREN = ON, LVP = ON, XINST = OFF
#pragma config WDTCPS = WDTCPS_31, WDTE = OFF
#pragma config WDTCWS = WDTCWS_7, WDTCCS = SC
#pragma config BBSIZE = BBSIZE_512, BBEN = OFF, SAFEN = OFF, DEBUG = OFF
#pragma config WRTB = OFF, WRTC = OFF, WRTD = OFF, WRTSAF = OFF, WRTAPP = OFF
#pragma config CP = OFF

#include <xc.h>
#include <stdio.h>
#include <stdint.h>

#define _XTAL_FREQ 64000000UL

/* ================= build option ================= */
#define BENCH_BYPASS        0   /* 0 = board as drawn, 1 = reworked bench board */

/* ================= thresholds (ADC on RA0, mV) =================
 * Designed levels after the x1.33 gain stage (schematic):
 *   cap closed ~0.26 V, low light ~1.06 V, room light ~3.07 V
 * LM393 trips at LDR_OUT ~0.55 V, i.e. ~0.64 V at the ADC, so the
 * ADC window below brackets the comparator threshold.               */
#if BENCH_BYPASS
#define MV_LID_OPEN       1500u
#define MV_LID_CLOSED     1500u
#define LID_INVERTED         1   /* reworked divider: higher = darker */
#define CMP_CHECK            0
#define RAIL_CHECK           0
#else
#define MV_LID_OPEN        650u  /* above -> cap open   */
#define MV_LID_CLOSED      500u  /* below -> cap closed */
#define LID_INVERTED         0
#define CMP_CHECK            1
#define RAIL_CHECK           1
#endif
#define MV_DISCONNECTED     30u  /* ~0 V: photoresistor unplugged    */
#define MV_RAIL           3250u  /* stuck at the 3.3 V rail           */

/* ================= timing (ms) ================= */
#define ADC_PERIOD_MS       10u
#define LID_CONFIRM_MS      20u
#define CMP_FAULT_MS      1000u
#define OFF_FAULT_MS       100u
#define RAIL_FAULT_MS     5000u
#define DOSE_CONFIRM_MS     50u
#define BTN_DEBOUNCE_MS     30u
#define BTN_STUCK_MS      3000u
#define STATUS_PERIOD_MS   500u

/* ================= buffered UART output ================= */
#define DBG_BUF  128u
#define HUB_BUF   32u
static volatile uint8_t dbg_buf[DBG_BUF], hub_buf[HUB_BUF];
static uint8_t dbg_head, dbg_tail, hub_head, hub_tail;
static uint8_t to_hub = 0;          /* putch target: 0 = USB debug, 1 = hub */

void putch(char c)                  /* used by printf; drops if buffer full */
{
    if (to_hub) {
        uint8_t n = (uint8_t)((hub_head + 1u) % HUB_BUF);
        if (n != hub_tail) { hub_buf[hub_head] = (uint8_t)c; hub_head = n; }
    } else {
        uint8_t n = (uint8_t)((dbg_head + 1u) % DBG_BUF);
        if (n != dbg_tail) { dbg_buf[dbg_head] = (uint8_t)c; dbg_head = n; }
    }
}

static void uart_service(void)      /* call every loop: moves bytes to the UARTs */
{
    while (dbg_tail != dbg_head && !U3FIFObits.TXBF) {
        U3TXB = dbg_buf[dbg_tail];
        dbg_tail = (uint8_t)((dbg_tail + 1u) % DBG_BUF);
    }
    while (hub_tail != hub_head && !U1FIFObits.TXBF) {
        U1TXB = hub_buf[hub_tail];
        hub_tail = (uint8_t)((hub_tail + 1u) % HUB_BUF);
    }
}

static void uart_flush(void)
{
    while (dbg_tail != dbg_head || hub_tail != hub_head) uart_service();
}

static void uart_init(void)
{
    /* UART3 -> Nano USB serial: TX RF0, RX RF1 */
    ANSELFbits.ANSELF0 = 0;  TRISFbits.TRISF0 = 0;
    ANSELFbits.ANSELF1 = 0;  TRISFbits.TRISF1 = 1;
    RF0PPS  = 0x26;                  /* U3TX */
    U3RXPPS = 0x29;                  /* RF1  */
    U3BRGH = 0x01;  U3BRGL = 0xA0;   /* 9600 @ 64 MHz */
    U3CON0 = 0x30;  U3CON2 = 0x00;  U3CON1 = 0x80;

    /* UART1 -> hub over J1: TX RC2 (pin 7), RX RC3 (pin 4) */
    ANSELCbits.ANSELC2 = 0;  TRISCbits.TRISC2 = 0;
    ANSELCbits.ANSELC3 = 0;  TRISCbits.TRISC3 = 1;
    WPUCbits.WPUC3 = 1;              /* RX idles high if the ribbon is unplugged */
    RC2PPS  = 0x20;                  /* U1TX */
    U1RXPPS = 0x13;                  /* RC3  */
    U1BRGH = 0x01;  U1BRGL = 0xA0;
    U1CON0 = 0x30;  U1CON2 = 0x00;  U1CON1 = 0x80;
}

/* ================= ADC ================= */
static void adc_init(void)
{
    ANSELAbits.ANSELA0 = 1;  TRISAbits.TRISA0 = 1;
    ADREF  = 0x00;                   /* VDD (3.3 V VTG) / VSS */
    ADPCH  = 0x00;                   /* ANA0 */
    ADACQ  = 0x20;
    ADCON0 = 0x00;
    ADCON0bits.CS = 1;               /* FRC clock */
    ADCON0bits.FM = 1;               /* right justified */
    ADCON0bits.ON = 1;
}

static uint16_t adc_mv(void)
{
    ADCON0bits.GO = 1;
    while (ADCON0bits.GO) { }
    uint16_t raw = ((uint16_t)ADRESH << 8) | ADRESL;
    return (uint16_t)(((uint32_t)raw * 3300UL) / 4095UL);
}

/* ================= GPIO ================= */
static void io_init(void)
{
    /* inputs */
    ANSELBbits.ANSELB0 = 0;  TRISBbits.TRISB0 = 1;   /* CMP_OUT    */
    ANSELDbits.ANSELD3 = 0;  TRISDbits.TRISD3 = 1;   /* SW1        */
    ANSELDbits.ANSELD0 = 0;  TRISDbits.TRISD0 = 1;   /* DOSE_READY */

    /* outputs */
    LATCbits.LATC5 = 0;  ANSELCbits.ANSELC5 = 0;  TRISCbits.TRISC5 = 0;  /* D4          */
    LATFbits.LATF2 = 0;  ANSELFbits.ANSELF2 = 0;  TRISFbits.TRISF2 = 0;  /* D3          */
    LATFbits.LATF3 = 1;  ANSELFbits.ANSELF3 = 0;  TRISFbits.TRISF3 = 0;  /* LED0 off    */
    LATDbits.LATD1 = 0;  ANSELDbits.ANSELD1 = 0;  TRISDbits.TRISD1 = 0;  /* LID_OPEN    */
    LATDbits.LATD2 = 0;  ANSELDbits.ANSELD2 = 0;  TRISDbits.TRISD2 = 0;  /* LID_FAULT   */
    LATDbits.LATD4 = 0;  ANSELDbits.ANSELD4 = 0;  TRISDbits.TRISD4 = 0;  /* HEARTBEAT_B */

#if BENCH_BYPASS
    /* rework only: RD5 (J5 pin 1) high = 3.3 V feed for the photoresistor */
    LATDbits.LATD5 = 1;  ANSELDbits.ANSELD5 = 0;  TRISDbits.TRISD5 = 0;
#endif
}

static void set_d4(uint8_t on)
{
    LATCbits.LATC5 = on;
#if BENCH_BYPASS
    LATFbits.LATF3 = 1;              /* RF3 powers the bypass: keep high */
#else
    LATFbits.LATF3 = on ? 0 : 1;     /* Nano LED0 (active low) mirrors D4 */
#endif
}

static void self_test(void)
{
    LATFbits.LATF2 = 1;  set_d4(1);  LATFbits.LATF3 = 0;
    __delay_ms(1000);
    LATFbits.LATF2 = 0;  set_d4(0);
}

/* ================= hub messages ================= */
static void send_lid(uint8_t lid)     { to_hub = 1; printf("LID:%u\r\n", lid);     to_hub = 0; }
static void send_fault(uint8_t fault) { to_hub = 1; printf("FAULT:%u\r\n", fault); to_hub = 0; }

/* ================= main ================= */
void main(void)
{
    io_init();
    adc_init();
    uart_init();
    self_test();

    printf("\r\nBoard B firmware v3 - Team 102 (lid sensing)%s\r\n",
           BENCH_BYPASS ? " [BENCH_BYPASS]" : "");
    uart_flush();

    uint16_t t_ms = 0;                         /* 1 ms counter, wraps at 60 s */
    uint16_t mv = 0;

    uint8_t  lid_open = 0, last_raw = 0;
    uint16_t raw_ms = 0;
    uint16_t disagree_ms = 0, off_ms = 0, rail_ms = 0;
    uint8_t  fault = 0;
    uint8_t  last_lid = 0xFF, last_fault = 0xFF;   /* force first report */

    uint8_t  dose = 0;  uint16_t dose_ms = 0;
    uint8_t  btn_raw_last = 0, btn = 0, btn_stuck = 0;
    uint16_t btn_ms = 0, btn_held_ms = 0;
    uint8_t  hub_rx_seen = 0;

    while (1)
    {
        /* ---------- every 10 ms: sensor + lid + fault logic ---------- */
        if ((t_ms % ADC_PERIOD_MS) == 0) {
            mv = adc_mv();

            /* lid from ADC with hysteresis */
            uint8_t raw = lid_open;
            if (mv > MV_LID_OPEN)        raw = 1;
            else if (mv < MV_LID_CLOSED) raw = 0;
#if BENCH_BYPASS
            raw = (mv >= MV_LID_OPEN) ? 1u : 0u;
#endif
            if (LID_INVERTED) raw = (uint8_t)!raw;

            if (raw == last_raw) { if (raw_ms < LID_CONFIRM_MS) raw_ms += ADC_PERIOD_MS; }
            else                 { raw_ms = 0; last_raw = raw; }
            if (raw_ms >= LID_CONFIRM_MS) lid_open = raw;

            /* fault 1: comparator disagrees with ADC */
#if CMP_CHECK
            if (PORTBbits.RB0 != lid_open) { if (disagree_ms <= CMP_FAULT_MS) disagree_ms += ADC_PERIOD_MS; }
            else                             disagree_ms = 0;
#endif
            /* fault 2: sensor disconnected (~0 V) */
            if (mv < MV_DISCONNECTED) { if (off_ms < OFF_FAULT_MS) off_ms += ADC_PERIOD_MS; }
            else                        off_ms = 0;
            /* fault 3: stuck at the 3.3 V rail */
#if RAIL_CHECK
            if (mv > MV_RAIL) { if (rail_ms < RAIL_FAULT_MS) rail_ms += ADC_PERIOD_MS; }
            else                rail_ms = 0;
#endif
            fault = (disagree_ms > CMP_FAULT_MS) || (off_ms >= OFF_FAULT_MS)
                 || (rail_ms >= RAIL_FAULT_MS);
        }

        /* ---------- DOSE_READY from hub (J1 pin 1), 50 ms confirm ---------- */
        if (PORTDbits.RD0 != dose) {
            if (++dose_ms >= DOSE_CONFIRM_MS) { dose = PORTDbits.RD0; dose_ms = 0; }
        } else dose_ms = 0;

        /* ---------- SW1 debug button: debounce + stuck detection ---------- */
        uint8_t b = !PORTDbits.RD3;                       /* 1 = pressed */
        if (b != btn_raw_last) { btn_raw_last = b; btn_ms = 0; }
        else if (btn_ms < BTN_DEBOUNCE_MS) btn_ms++;
        if (btn_ms >= BTN_DEBOUNCE_MS && b != btn) {
            btn = b;
            if (btn && !btn_stuck) {                     /* clean press */
                send_lid(lid_open);  send_fault(fault);
                printf("SW1: status re-sent to hub\r\n");
            }
        }
        if (btn) { if (btn_held_ms < BTN_STUCK_MS) btn_held_ms++; else btn_stuck = 1; }
        else     { btn_held_ms = 0; btn_stuck = 0; }

        /* ---------- UART1 from hub (J1 pin 4): '?' = status request ---------- */
        while (!U1FIFObits.RXBE) {
            uint8_t c = U1RXB;
            hub_rx_seen = 1;
            if (c == '?') { send_lid(lid_open); send_fault(fault); }
        }

        /* ---------- outputs ---------- */
        uint8_t beat = (t_ms % 1000u) < 500u;            /* 1 Hz */
        LATFbits.LATF2 = beat;                           /* D3          */
        LATDbits.LATD4 = beat;                           /* HEARTBEAT_B */
        LATDbits.LATD1 = lid_open;                       /* LID_OPEN    */
        LATDbits.LATD2 = fault;                          /* LID_FAULT   */

        uint8_t d4;
        if (fault)          d4 = (t_ms % 100u) < 50u;    /* 10 Hz strobe          */
        else if (lid_open)  d4 = 1;                      /* cap open: solid on    */
        else if (dose)      d4 = (t_ms % 250u) < 125u;   /* dose due: 4 Hz blink  */
        else                d4 = 0;                      /* closed, nothing due   */
        set_d4(d4);

        /* ---------- hub messages on change ---------- */
        if (lid_open != last_lid)  { send_lid(lid_open);  last_lid = lid_open; }
        if (fault != last_fault)   { send_fault(fault);   last_fault = fault; }

        /* ---------- debug status every 0.5 s ---------- */
        if ((t_ms % STATUS_PERIOD_MS) == 0) {
            printf("light=%4u mV lid=%s cmp=%u fault=%u dose=%u btn=%u%s rx=%u\r\n",
                   mv, lid_open ? "OPEN  " : "CLOSED", (unsigned)PORTBbits.RB0,
                   fault, dose, btn, btn_stuck ? "(stuck)" : "", hub_rx_seen);
            hub_rx_seen = 0;
        }

        uart_service();
        __delay_ms(1);
        if (++t_ms >= 60000u) t_ms = 0;
    }
}
```
