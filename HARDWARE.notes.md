## 8 KB Memory Socket (27C64 / 2764 / 28C64 / FM1608)
This document is mostly AI generated (
The 28-pin JEDEC memory socket supports 8 KB × 8 devices across **27C64 / 2764** UV EPROMs, **28C64** EEPROMs, and **FM1608** FRAMs. For standard read-only operation, no wiring changes are required when swapping between these devices, provided `/CE` is properly decoded for FM1608 compatibility and `Pin 27` remains write-protected.

### Bank Selection (Four 2 KB Banks)

When the socket is mapped into a **2 KB** host address window (`A0–A10` driven by the address bus), `A12` (`Pin 2`) and `A11` (`Pin 23`) select one of four **2 KB** banks via a 2-position DIP switch (`SW1`, `SW2`). Each bank-select line has a **4.7 kΩ** pull-down resistor to `GND` and connects to `+5V` when its switch is `ON`:

* **4.7 kΩ pull-down:** Holds `A11` and `A12` cleanly low against NMOS input leakage currents while drawing ~1.06 mA at `+5V` when switched high.

| `SW1` (`Pin 2` / `A12`) | `SW2` (`Pin 23` / `A11`) | Bank | Device Offset |
| :--- | :--- | :--- | :--- |
| `OFF` (`0`) | `OFF` (`0`) | **Bank 0** | `0x0000–0x07FF` |
| `OFF` (`0`) | `ON` (`1`) | **Bank 1** | `0x0800–0x0FFF` |
| `ON` (`1`) | `OFF` (`0`) | **Bank 2** | `0x1000–0x17FF` |
| `ON` (`1`) | `ON` (`1`) | **Bank 3** | `0x1800–0x1FFF` |

### Write-Enable Jumper (`JP_WE` — Pin 27)

A 3-pin jumper on `Pin 27` (`/PGM` on 2764/27C64, `/WE` on 28C64 and FM1608) selects between read-only write protection and in-circuit write access (for example, copying data from a RAM bank into a 28C64 or FM1608):

| Jumper Position | `Pin 27` Connection | Allowed Devices | Mode |
| :--- | :--- | :--- | :--- |
| **1–2 (Default)** | `+5V` via 4.7 kΩ pull-up / `Vcc` | **27C64 / 2764**, 28C64, FM1608 | **Read-Only / Write-Protected** (Required for UV EPROMs) |
| **2–3** | System `/WE` | **28C64**, **FM1608** | **Read / Write Enabled** (In-circuit programming) |

### Control Signals & Pin Summary

Keep `Pin 20` (`/CE`) and `Pin 22` (`/OE`) **separate**:

* **`Pin 20` (`/CE`):** Driven by qualified address/window decode logic. Do not tie permanently to `GND`. The **FM1608** latches `A0–A12` on each falling edge of `/CE` and requires `/CE` to return high between cycles to precharge.
* **`Pin 22` (`/OE`):** Driven by qualified address select gated with the system **Read** strobe (`/RD` or `/MEMRD`), staying `HIGH` during writes to avoid data-bus contention on **28C64** and **FM1608**.
* **`Pin 1` (`VPP` / `RDY/BUSY` / `NC`):** Tied to `+5V` through a **4.7 kΩ** pull-up resistor—holding `VPP` high in read mode for 2764/27C64, providing a pull-up for open-drain `RDY/BUSY` on 28C64 variants, and remaining harmless on `NC` pins.

| Pin | 2764 / 27C64 | 28C64 | FM1608 | Socket / Bus Connection |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `VPP` | `RDY/BUSY` / `NC` | `NC` | 4.7 kΩ pull-up to `+5V` |
| **2** | `A12` | `A12` | `A12` | `SW1` (`+5V` when `ON`) + 4.7 kΩ pull-down to `GND` |
| **20** | `/CE` | `/CE` | `/CE` | Qualified address/window select (toggles per cycle) |
| **22** | `/OE` | `/OE` | `/OE` | Qualified address select + Read strobe (`HIGH` on write) |
| **23** | `A11` | `A11` | `A11` | `SW2` (`+5V` when `ON`) + 4.7 kΩ pull-down to `GND` |
| **26** | `NC` | `NC` | `NC` | Unconnected (or `+5V`) |
| **27** | `/PGM` | `/WE` | `/WE` | 3-pin jumper: `+5V` (default / EPROM) or system `/WE` (28C64/FM1608) |

### Operational Notes

* **UV EPROMs (2764 / 27C64):** Always keep `JP_WE` on `+5V` (read-only). Do not assert `/WE` onto `Pin 27` with a UV EPROM installed.
* **FM1608 FRAM:** Supports byte writes at full bus speed with zero wait states and high endurance; ensure `/CE` toggles high between accesses.
* **28C64 EEPROM:** Requires an internal write cycle (~5–10 ms) after writes; firmware must delay or poll data status (`I/O7` / `I/O6`) before subsequent writes or reads.

### 28C64 Write-Cycle Timing & Status Polling (Reference)

When writing to a **28C64** EEPROM via `Pin 27` (`/WE`), hardware strobes the byte into an internal write latch and starts a self-timed internal programming cycle:

* **Internal write duration:** Typically **5 ms to 10 ms** per byte or page (check the exact part datasheet; `tWC` is commonly up to 10 ms). During this window, the array is busy internally and does not immediately accept normal read/write transactions at that address.
* **`/WE` vs. `/CE` write control:** Keep `/CE` (`Pin 20`) asserted during the write window while `/OE` (`Pin 22`) stays **HIGH** (outputs disabled) and `/WE` (`Pin 27`) pulses low to latch the address (falling edge) and data (rising edge).
* **Data polling (`I/O7` / `/DATA` polling):** After initiating a write, software can repeatedly read the written address with `/CE` low, `/OE` low, and `/WE` high:
  * While the internal write cycle is **in progress**, `I/O7` reads as the **complement (inverted value)** of the written bit 7.
  * Once the internal write cycle **finishes**, `I/O7` returns the **true** bit 7 value, and valid data is ready.
* **Toggle bit (`I/O6`):** On many 28C64 devices, consecutive reads to the socket while a write cycle is active cause `I/O6` to toggle between `0` and `1` on each read, stopping once programming completes.
* **Software Data Protection (SDP):** Some 28C64 variants (such as AT28C64B) support an optional 3-byte unlock sequence before writes take effect; if SDP is not enabled, standard single-byte writes execute directly.
* **Contrast with FM1608 FRAM:** The **FM1608** requires **no** write-cycle delay, no `/DATA` polling, and no SDP sequence—data is non-volatile on the rising edge of `/WE` or `/CE` at full bus speed.

### SRAM Layout (4 KB Fixed + Two Banked 2 KB Buffer Banks = 6 KB Total)

Within the 6507's 8 KB address space (`$0000–$1FFF`), an 8 KB × 8 SRAM (`6264`) provides **6 KB** of accessible RAM: a **4 KB fixed** base region plus a **2 KB banked** buffer window selected by the `RAM_BANK` flip-flop in the **GAL22V10**.

* **Fixed region (`$0000–$0FFF`):** Always mapped to a fixed 4 KB block for stack, working variables, and resident code.
* **Banked buffer window (`$1000–$17FF`):** 2 KB window switched between two 2 KB banks (`RAM_BANK = 0` or `1`) for data buffers, staging, or block transfers.
* **Bank register (`$1FE9`):** Writing to `$1FE9` (inside the `$1FE0–$1FEF` I/O block) updates `RAM_BANK`. `/RESET` initializes `RAM_BANK` to `0`.

| Address Range | Size | Role |
| :--- | :---: | :--- |
| `$0000–$0FFF` | 4 KB | Fixed SRAM |
| `$1000–$17FF` | 2 KB | Banked SRAM window (`RAM_BANK` 0 / 1) |
| `$1800–$1FFF` | 2 KB | ROM / EEPROM / FRAM window (with `$1FE0–$1FEF` I/O decode) |