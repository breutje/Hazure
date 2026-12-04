# Hardware


## Memory map

The memory map in 1kB blocks:

| From  | To    | Function                    |
| ----- | ----- | --------------------------- |
| $0000 | $03FF | RAM, including zero page    |
| $0400 | $07FF | RAM                         |
| $0800 | $0BFF | RAM                         |
| $0C00 | $0FFF | RAM                         |
| $1000 | $13FF | RAM0, RAM1 (`/RAM_BANK`)    |
| $1400 | $17FF | RAM0, RAM1 (`/RAM_BANK`)    |
| $1800 | $1BFF | ROM                         |
| $1C00 | $1FFF | ROM, I/O and reset vectors  |

The ROM's are selected using two DIP switches and have 4 banks of 2 kB each.

## I/O
I/O is a block of 16 bytes from $1FE0 to $1FEF.
This means it is inside the ROM address space.
Independent of the ROM switches, $1FE0 to $1FEF is I/O space.

| Address | Function                        |
| ------- | ------------------------------- |
| $1FE0   | ACIA #1 Data Register           |
| $1FE1   | ACIA #1 Status Register         |
| $1FE2   | ACIA #1 Command Register        |
| $1FE3   | ACIA #1 Control Register        |
| $1FE4   | ACIA #2 Data Register           |
| $1FE5   | ACIA #2 Status Register         |
| $1FE6   | ACIA #2 Command Register        |
| $1FE7   | ACIA #2 Control Register        |
| $1FE8   | POST / Blinkenlights            |
| $1FE9   | `RAM_BANK` switch on bit 7      |
| $1FEA   | PCF8584 Data register           |
| $1FEB   | PCF8584 Control/Status register |

## ROM Socket
The ROM socket accepts 27C64 (or 2764) EPROMs, 28C64 EEPROMs or FM1608 FRAMs.
There is one jumper: write protect / enable.

| Pin | 27C64     | 28C64         | FM1608 | Remark                               |
| :-: | --------- | ------------- | ------ | ------------------------------------ |
|  1  | VPP /VCC  | RDY-/BUSY /NC | NC     | 4.7k pull-up to Vcc                  |
|  2  | A12       | A12           | A12    | 4.7k pull-down ROM1 switch to GND    |
| 20  | /CE       | /CE           | /CE    | Qualified to address/window select   |
| 22  | /OE       | /OE           | /OE    | Qualified to address select and READ |
| 23  | A11       | A11           | A11    | 4.7k pull-down ROM0 switch to GND    |
| 26  | NC        | NC            | NC     | leave unconnected                    |
| 27  | /PGM      | /WE           | /WE    | jumper: Vcc or qualified /WE         |

> **ROM Control Signal Notes:**
> * **`Pin 20` (`/CE` — Chip Enable):** Driven by qualified address/window decode logic. Must toggle between accesses for **FM1608** FRAM so addresses latch on the falling edge and the array precharges while high.
> * **`Pin 22` (`/OE` — Output Enable):** Driven by qualified address select gated with the system **Read** strobe (`/RD` or `/MEMRD`), remaining **HIGH** during write cycles to prevent data-bus contention when writing to **28C64** or **FM1608** devices from RAM.

#### Write-Enable Jumper (`JP_WE` — Pin 27)
A 3-pin header controls `Pin 27` (`/PGM` on 2764, `/WE` on 28C64 and FM1608):

| Jumper Setting    | Pin 27 Connection | Supported Devices               | Behavior                                                 |
| :---------------- | :---------------- | :------------------------------ | :------------------------------------------------------- |
| **1–2 (Default)** | `+5V` (`Vcc`)     | **2764 / 27C64**, 28C64, FM1608 | **Read-Only / Write-Protected** (Required for UV EPROMs) |
| **2–3**           | System `/WE`      | **28C64**, **FM1608**           | **Read / Write Enabled** (In-circuit programmable)       |

> **Device Write & Bus Notes:**
> * **Chip Enable (`Pin 20` / `/CE`):** Must be driven by decoded address/bus logic (never tied permanently to `GND`). The FM1608 latches `A0–A12` on every falling edge of `/CE` and requires `/CE` to return high between accesses.
> * **28C64 Write Timing:** Unlike the FM1608 (which writes at full bus speed with zero wait states), the 28C64 requires a **5–10 ms** internal write cycle per byte/page; software must poll `DQ7`/`DQ6` or delay between writes.
> * **Bank Switching:** `A12` (`Pin 2`) and `A11` (`Pin 23`) are pulled down to `GND` via **4.7 kΩ** resistors and switched to `+5V` via a 2-position DIP switch to select one of four 2 KB banks (`0x0000–0x07FF` through `0x1800–0x1FFF`).

## Power & USB
Power is provided by an USB-C connector and two 5.1 kΩ resistors.
The connector will be an USB4085-GF-A through-hole USB-C connector.
There may be a possibility to use a MCP2221 to connect the USB to ACIA #1


## I²C
I²C may be provided though a PCF8584 I²C-bus controller.
This does require an additional 12MHz oscillator.
Investigate: possbily can be divided to provide 2MHz or 1MHz CPU clock as well.
