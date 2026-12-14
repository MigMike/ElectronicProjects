# Z80 3-Digit Matrix Keypad Calculator

A standalone, retro-computing 3-digit calculator (`000–999`) powered by a **Zilog Z80 CPU** and an **AT28C16 Parallel EEPROM**, featuring a **4×4 matrix keypad** for input and **three 7-segment displays** driven by **74LS47 BCD decoders**.

---

## 1. Project Overview & Evolution

This project evolved through three distinct architectural phases before arriving at the final Z80 hardware implementation:

1. **Phase 1: Dynamic Counter Prototype:** Started with a basic binary-to-BCD counting loop (`0–60`) using 8-position DIP switches for limit selection and dual 7-segment displays.
2. **Phase 2: Standalone ATmega328P Architecture:** Temporarily pivoted to a standalone ATmega328P microcontroller (pulled from an Arduino Uno) to rapidly prototype the arithmetic state machine, expand the output to 3 digits (`000–999`) via a `74HC595` shift register, and transition from DIP switches to a `4×4` matrix keypad with full `+`, `-`, `×`, and `÷` support.
3. **Phase 3: Pure Z80 + AT28C16 System (Current):** Migrated the finalized 3-digit keypad calculator logic onto a discrete Z80 microprocessor architecture with external SRAM, memory-mapped ROM (`AT28C16`), and port-decoded parallel I/O latches.

---

## 2. System Hardware Architecture

### Core Bill of Materials (BOM)

* **CPU:** Zilog Z80 (NMOS or CMOS, clocked at 1–4 MHz via canned crystal oscillator)
* **ROM:** AT28C16 (2K × 8 Parallel EEPROM)
* **RAM:** 6116 (2K × 8) or 6264 (8K × 8) Static RAM
* **Address / Control Glue Logic:**
  * `74LS138` (3-to-8 Line Decoder for I/O port selection)
  * `74LS32` (Quad 2-Input OR Gate for gating $\overline{\text{MREQ}}/\overline{\text{IORQ}}$ with $\overline{\text{RD}}/\overline{\text{WR}}$)
  * `74LS04` (Hex Inverter for $A_{15}$ RAM/ROM chip-select banking)
* **I/O Latches & Buffers:**
  * `2× 74LS374` (Octal D-Type Flip-Flops for 3-digit display outputs)
  * `1× 74LS175` (Quad D-Type Flip-Flop for driving keypad rows)
  * `1× 74LS244` (Octal Tri-State Buffer for reading keypad columns)
* **Display & Input Peripherals:**
  * `3× 74LS47` (BCD-to-7-Segment Decoders)
  * `3× Common Anode 7-Segment Displays` + `21× 330 Ω` current-limiting resistors
  * `1× 4×4 Matrix Keypad` + `4× 10 kΩ` pull-up resistors
  * `1× 0.1 µF` decoupling capacitor per IC + reset circuit (`10 kΩ` resistor, `10 µF` capacitor, tactile button)

### Bench Setup and Bring-Up

Arrange the Z80, AT28C16 EEPROM, SRAM, and address/control logic around the shared address and data buses. Place the I/O decoder and latches between the CPU bus and the display/keypad connections. Keep the bus wiring short, connect all grounds together, and fit a `0.1 µF` decoupling capacitor close to each IC's power pins. Use a regulated `+5 V` supply for the Z80 and 74LS logic.

Bring the circuit up in stages:

1. With power off, check IC orientation, power and ground rails, and the reset circuit. Set the oscillator within the documented `1–4 MHz` range.
2. Power the CPU, clock, reset, ROM, RAM, and bus-decoding section first. Check the supply voltage and confirm the clock and reset signals before connecting the peripherals.
3. Program and verify the AT28C16 with the EEPROM programmer separately. Disconnect the programmer before placing the EEPROM on the system bus so two devices do not drive the data bus at once.
4. Add the display latches, `74LS47` decoders, common-anode displays, and their `330 Ω` segment resistors. Then connect the keypad, row driver, column buffer, and `10 kΩ` column pull-ups.
5. Run the calculator firmware and check display output, keypad scanning, and arithmetic operations.

The [bench setup video](images/bench-setup.mp4) shows the physical arrangement.

---

### Memory Map

| Address Range | Device | Size | Chip Enable ($\overline{\text{CE}}$) Logic | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `0x0000 – 0x07FF` | **AT28C16 EEPROM** | 2 KB | $\overline{\text{MREQ}} + A_{15}$ | Stores Z80 machine code firmware |
| `0x8000 – 0x8FFF` | **6116 / 6264 SRAM** | 2–8 KB | $\overline{\text{MREQ}} + \overline{A_{15}}$ | System Stack (`SP`) & calculator variables |

#### RAM Variable Allocation

* `0x8000 – 0x8001` (`OP_A`): 16-bit unsigned Operand A / Running Result
* `0x8002 – 0x8003` (`OP_B`): 16-bit unsigned Operand B
* `0x8004` (`CURR_OP`): ASCII code of active operator (`+`, `-`, `*`, `/`)
* `0x8005` (`STATE`): Input state flag (`0` = Entering A, `1` = Entering B, `2` = Displaying Result)
* `0x8FFF` (`SP`): Top of Stack (grows downward)

---

### I/O Port Map (`74LS138` Decoded)

The `74LS138` decodes $A_0, A_1, A_2$ whenever $\overline{\text{IORQ}}$ goes `LOW`:

| Port | Direction | Hardware IC | Data Bus Mapping | Function |
| :--- | :--- | :--- | :--- | :--- |
| **`0x00`** | `OUT` ($\overline{Y0} + \overline{\text{WR}}$) | `74LS374` #1 | $D_0\text{–}D_3$: Units BCD<br>$D_4\text{–}D_7$: Tens BCD | Drives Units & Tens `74LS47` decoders |
| **`0x01`** | `OUT` ($\overline{Y1} + \overline{\text{WR}}$) | `74LS374` #2 | $D_0\text{–}D_3$: Hundreds BCD | Drives Hundreds `74LS47` decoder |
| **`0x02`** | `OUT` ($\overline{Y2} + \overline{\text{WR}}$) | `74LS175` | $D_0\text{–}D_3$: Rows 1–4 | Drives active-LOW keypad row scan lines |
| **`0x03`** | `IN` ($\overline{Y3} + \overline{\text{RD}}$) | `74LS244` | $D_0\text{–}D_3$: Cols 1–4 | Reads keypad columns (with `10 kΩ` pull-ups) |

---

## 3. Keypad Layout & User Workflow

### 4×4 Matrix Key Mapping

```text
+-----+-----+-----+-----+
|  1  |  2  |  3  |  +  |  <- Row 1 (D0)
+-----+-----+-----+-----+
|  4  |  5  |  6  |  -  |  <- Row 2 (D1)
+-----+-----+-----+-----+
|  7  |  8  |  9  |  *  |  <- Row 3 (D2)
+-----+-----+-----+-----+
|  C  |  0  |  =  |  /  |  <- Row 4 (D3)
+-----+-----+-----+-----+
   ^     ^     ^     ^
  C1    C2    C3    C4
 (D0)  (D1)  (D2)  (D3)
```

### Operation Steps

1. **Power-On / Clear (`C`):** Initializes all registers and displays `000`.
2. **Enter Operand A:** Type up to 3 digits (`0–999`). Pressing additional digits beyond 3 is safely ignored.
3. **Select Operator (`+`, `-`, `*`, `/`):** Locks in Operand A and prepares Operand B. Pressing an operator while already entering Operand B chains the calculation automatically.
4. **Enter Operand B & Equals (`=`):** Computes the 16-bit result, clamps overflow to `999` (and negative subtraction to `000`), displays the result, and stores it in `OP_A` for follow-up operations.

---

## 4. Z80 Assembly Firmware (`calc.asm`)

```z80
; ============================================================================
; Z80 3-Digit Keypad Calculator (+, -, *, /)
; ROM: 0x0000 - 0x07FF (AT28C16) | RAM: 0x8000+
; ============================================================================

        ORG 0000H

OP_A    EQU 8000H       ; 16-bit Operand A (2 bytes)
OP_B    EQU 8002H       ; 16-bit Operand B (2 bytes)
CURR_OP EQU 8004H       ; Current operator ASCII ('+','-','*','/')
STATE   EQU 8005H       ; 0 = Entering A, 1 = Entering B, 2 = Showing Result

START:
        DI
        LD SP, 8FFFH    ; Initialize Stack Pointer in SRAM
        CALL RESET_CALC

MAIN_LOOP:
        CALL GET_KEY    ; Blocks until a debounced key ASCII is in A
        CP 'C'
        JR Z, DO_CLEAR

        CP '0'
        JR C, CHECK_OP
        CP '9'+1
        JR NC, CHECK_OP
        CALL HANDLE_DIGIT
        JR MAIN_LOOP

CHECK_OP:
        CP '='
        JR Z, HANDLE_EQ
        CALL HANDLE_OP
        JR MAIN_LOOP

DO_CLEAR:
        CALL RESET_CALC
        JR MAIN_LOOP

RESET_CALC:
        LD HL, 0
        LD (OP_A), HL
        LD (OP_B), HL
        XOR A
        LD (CURR_OP), A
        LD (STATE), A
        CALL DISPLAY_HL
        RET

HANDLE_DIGIT:
        SUB '0'
        LD C, A
        LD A, (STATE)
        CP 2
        JR NZ, HD_CONT
        PUSH BC
        CALL RESET_CALC
        POP BC
HD_CONT:
        LD A, (STATE)
        OR A
        JR NZ, HD_B
        LD HL, (OP_A)
        CALL APPEND_DIG
        LD (OP_A), HL
        CALL DISPLAY_HL
        RET
HD_B:
        LD HL, (OP_B)
        CALL APPEND_DIG
        LD (OP_B), HL
        CALL DISPLAY_HL
        RET

APPEND_DIG:
        LD DE, 100
        PUSH HL
        OR A
        SBC HL, DE
        POP HL
        RET NC          ; Ignore if already >= 100 (3-digit max)
        ADD HL, HL      ; *2
        LD D, H
        LD E, L
        ADD HL, HL      ; *4
        ADD HL, HL      ; *8
        ADD HL, DE      ; *10
        LD B, 0
        ADD HL, BC      ; + digit
        RET

HANDLE_OP:
        LD B, A
        LD A, (STATE)
        CP 1
        JR NZ, HO_SET
        PUSH BC
        CALL COMPUTE
        POP BC
HO_SET:
        LD A, B
        LD (CURR_OP), A
        LD HL, 0
        LD (OP_B), HL
        LD A, 1
        LD (STATE), A
        RET

HANDLE_EQ:
        LD A, (STATE)
        CP 1
        RET NZ
        CALL COMPUTE
        LD A, 2
        LD (STATE), A
        RET

COMPUTE:
        LD HL, (OP_A)
        LD DE, (OP_B)
        LD A, (CURR_OP)
        CP '+'
        JR Z, DO_ADD
        CP '-'
        JR Z, DO_SUB
        CP '*'
        JR Z, DO_MUL
        CP '/'
        JR Z, DO_DIV
        RET

DO_ADD:
        ADD HL, DE
        JR SAVE_RES

DO_SUB:
        OR A
        SBC HL, DE
        JR NC, SAVE_RES
        LD HL, 0        ; Clamp negative results to 0
        JR SAVE_RES

DO_MUL:                 ; 16-bit shift-and-add: HL = HL * DE
        LD B, H
        LD C, L
        LD HL, 0
        LD A, 16
MUL_LP:
        ADD HL, HL
        SLA E
        RL D
        JR NC, MUL_NX
        ADD HL, BC
MUL_NX:
        DEC A
        JR NZ, MUL_LP
        JR SAVE_RES

DO_DIV:                 ; 16-bit restoring division: HL = HL / DE
        LD A, D
        OR E
        JR NZ, DIV_OK
        LD HL, 999      ; Divide-by-zero indicator = 999
        JR SAVE_RES
DIV_OK:
        LD B, H
        LD C, L
        LD HL, 0
        LD A, 16
DIV_LP:
        SLA C
        RL B
        ADC HL, HL
        SBC HL, DE
        JR NC, DIV_1
        ADD HL, DE
        JR DIV_NX
DIV_1:
        INC C
DIV_NX:
        DEC A
        JR NZ, DIV_LP
        LD H, B
        LD L, C

SAVE_RES:
        PUSH HL
        LD DE, 1000
        OR A
        SBC HL, DE
        POP HL
        JR C, SR_OK
        LD HL, 999
SR_OK:
        LD (OP_A), HL
        CALL DISPLAY_HL
        RET

DISPLAY_HL:
        LD C, 0
DISP_100:
        LD DE, 100
        OR A
        SBC HL, DE
        JR C, DISP_100_DONE
        INC C
        JR DISP_100
DISP_100_DONE:
        ADD HL, DE
        LD A, C
        OUT (01H), A    ; Port 0x01 -> Hundreds 74LS47

        LD A, L
        LD B, 0
DISP_10:
        CP 10
        JR C, DISP_10_DONE
        SUB 10
        INC B
        JR DISP_10
DISP_10_DONE:
        SLA B
        SLA B
        SLA B
        SLA B
        OR B
        OUT (00H), A    ; Port 0x00 -> Tens (high nibble) & Units (low nibble)
        RET

GET_KEY:
        LD B, 0
        LD C, 0FEH      ; Row 0 LOW (11111110)
SCAN_ROW:
        LD A, C
        OUT (02H), A    ; Port 0x02 -> Keypad rows
        IN A, (03H)     ; Port 0x03 -> Keypad columns
        AND 0FH
        CP 0FH
        JR NZ, KEY_FOUND
        RLC C
        INC B
        LD A, B
        CP 4
        JR NZ, SCAN_ROW
        JR GET_KEY

KEY_FOUND:
        LD D, 0
COL_LP:
        RRA
        JR NC, COL_HIT
        INC D
        JR COL_LP
COL_HIT:
        LD A, B
        ADD A, A
        ADD A, A
        ADD A, D
        LD HL, KEY_TBL
        LD E, A
        LD D, 0
        ADD HL, DE
        LD E, (HL)

        CALL DEBOUNCE_DLY
WAIT_REL:
        IN A, (03H)
        AND 0FH
        CP 0FH
        JR NZ, WAIT_REL
        CALL DEBOUNCE_DLY
        LD A, E
        RET

DEBOUNCE_DLY:
        LD HL, 1500H
DB_LP:
        DEC HL
        LD A, H
        OR L
        JR NZ, DB_LP
        RET

KEY_TBL:
        DB '1','2','3','+'
        DB '4','5','6','-'
        DB '7','8','9','*'
        DB 'C','0','=','/'

        END
```

---

## 5. Challenges Faced & Engineering Solutions

Building and migrating this system across microcontroller and discrete microprocessor architectures introduced several hardware and software challenges:

### 1. AT28C16 EEPROM Programming Timing & Bus Contention

* **Challenge:** Early attempts to flash the `AT28C16` resulted in corrupted or unprogrammed (`0xFF`) bytes. Unlike SRAM, the AT28C16 requires an internal charge-pump write cycle ($t_{WC} \approx 10\text{ ms}$) after pulsing $\overline{\text{WE}}$, and leaving Output Enable ($\overline{\text{OE}}$) active while driving data pins causes bus contention.
* **Solution:** Built a custom Arduino-based parallel EEPROM burner utilizing two `74HC595` shift registers for address lines $A_0\text{–}A_{10}$, explicitly disabled $\overline{\text{OE}}$ (`HIGH`) prior to switching Arduino data pins to `OUTPUT`, and enforced a `12 ms` write-cycle delay followed by read-back verification for every byte.

### 2. I/O Pin Exhaustion vs. Parallel Bus Architecture

* **Challenge:** During the standalone ATmega328P prototyping phase, expanding from 2 digits to 3 digits exhausted the 20 available GPIO pins (8 keypad lines + 8 direct BCD lines for Units/Tens left only 3 pins for the Hundreds digit).
* **Solution:** Solved on the ATmega328P by serializing the Hundreds BCD nibble through a `74HC595` shift register. When transitioning back to the Z80, the native 8-bit parallel data bus eliminated the shift-register bottleneck—allowing two `74LS374` octal latches on Ports `0x00` and `0x01` to update all three `74LS47` decoders in two clock-synchronized `OUT` instructions.

### 3. Lack of Internal RAM on the Z80 CPU

* **Challenge:** While the ATmega328P includes 2 KB of internal SRAM, a bare Z80 CPU has no internal memory for variables or return addresses. Executing `CALL`, `RET`, `PUSH`, or `POP` without writable memory causes the program counter to crash.
* **Solution:** Added a `6116`/`6264` static RAM chip mapped to upper memory (`0x8000+`) via $A_{15}$ decoding, initializing the Stack Pointer (`SP`) to `0x8FFF` at boot so subroutines and 16-bit arithmetic operations execute reliably.

### 4. Hardware Arithmetic & Binary-to-BCD Conversion in Assembly

* **Challenge:** The Z80 instruction set lacks native hardware multiplication (`MUL`), division (`DIV`), and multi-digit decimal display instructions, and the `74LS47` decoders only accept 4-bit BCD (`0–9`) rather than raw binary.
* **Solution:** Implemented 16-bit shift-and-add multiplication (`DO_MUL`), 16-bit restoring division with divide-by-zero trapping (`DO_DIV`), and a repeated-subtraction binary-to-BCD routine (`DISPLAY_HL`) that splits 16-bit binary values into Hundreds, Tens, and Units nibbles.

### 5. Display Overflow & Negative Number Limitations

* **Challenge:** Three `74LS47` decoders can only represent unsigned integers from `000` to `999` and cannot render a minus (`-`) sign without custom segment wiring.
* **Solution:** Added boundary clamping in firmware so subtraction underflows (`OP_A < OP_B`) clamp cleanly to `000`, products or sums exceeding `999` clamp to `999`, and division by zero outputs `999` as a visual error state.

### 6. Mechanical Switch Bounce & Serial Pin Conflicts

* **Challenge:** Unfiltered mechanical bounce on DIP switches and keypad contacts caused single presses to register as multiple digits, while using UART pins (`D0`/`D1`) during breadboard prototyping interfered with USB flashing.
* **Solution:** Implemented software debounce delays (`1500H` loop iterations on the Z80; `30 ms` press/release delays on the ATmega328P) with full key-release polling (`WAIT_REL`), and isolated bus/programming lines during EEPROM flashing.

### Additional Resources:
1. [Z80 CPU Datasheet](https://www.alldatasheet.com/datasheet-pdf/view/80481/ZILOG/Z80.html)
2. [AT28C16 EEPROM Datasheet](https://www.alldatasheet.com/datasheet-pdf/view/95094/ATMEL/AT28C16.html)
3. [6116 RAM Datasheet](https://www.alldatasheet.com/datasheet-pdf/view/2021782/SYC/6116.html)
