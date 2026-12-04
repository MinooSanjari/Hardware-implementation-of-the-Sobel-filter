# Hardware Implementation of the Sobel Edge Detection Filter

An RTL implementation, SystemVerilog Assertion (SVA) verification suite, and FPGA synthesis study of the **Sobel edge detection filter** targeting the Xilinx Zynq-7020 (`xc7z020clg400-1`).

---

## 1. Sobel Algorithm Overview

The Sobel operator detects edges by approximating the spatial intensity gradient of a grayscale image $I$ using two $3 \times 3$ convolution kernels for the horizontal ($G_x$) and vertical ($G_y$) directions:

$$
G_x = \begin{bmatrix}
-1 & 0 & +1 \\
-2 & 0 & +2 \\
-1 & 0 & +1
\end{bmatrix} * I, \qquad
G_y = \begin{bmatrix}
-1 & -2 & -1 \\
 0 &  0 &  0 \\
+1 & +2 & +1
\end{bmatrix} * I
$$

To avoid expensive hardware square-root and squaring operations ($\sqrt{G_x^2 + G_y^2}$), this design uses the **simplified hardware-friendly gradient magnitude** formula:

$$
G = |G_x| + |G_y|
$$

The resulting value $G$ is clamped (saturated) to the 8-bit unsigned range $[0, 255]$:

$$
\text{pixel\_out} = \begin{cases}
255, & \text{if } |G_x| + |G_y| > 255 \\
|G_x| + |G_y|, & \text{otherwise}
\end{cases}
$$

> **Border Handling:** The RTL core processes all valid $3 \times 3$ windows across a $640 \times 853$ image, producing $638 \times 851 = 542,938$ interior output pixels. Border pixels around the 1-pixel perimeter are padded in the testbench (`build_full_image` in `tb/top_tb.sv`) to reconstruct the full $640 \times 853$ output image.

---

## 2. Hardware Architecture

The top-level module ([`rtl/top.sv`](rtl/top.sv)) connects two main subsystems via a `window_ready` / `read_pixel` handshake:

<p align="center">
  <img src="docs/elaborated_design.png" alt="Top-level elaborated schematic" width="800"/>
</p>

### 2.1 Line Buffer & Window Generator (`lb_and_window`)
Implemented in [`rtl/linebuffer.sv`](rtl/linebuffer.sv), [`rtl/counter.sv`](rtl/counter.sv), and [`rtl/register.sv`](rtl/register.sv):
- **Storage:** A $3 \times 640 \times 8$-bit register array (`LineBuffer`) stores three consecutive image rows. At the end of each row, `shift_up` shifts rows `1 -> 0` and `2 -> 1`, while incoming pixels are written into row `2` using `col_cnt` (`lb_pointer`).
- **Window Formation:** From `lb_pointer`, the 8 surrounding neighbors of the $3 \times 3$ window (excluding the center pixel, which has weight `0` in both $G_x$ and $G_y$) are packed into a 64-bit `window_reg`.
- **Control FSM:** `cnt_LineBuffer_and_windowreg` fills the first two rows and the first 3 pixels of the third row (`FIRST_ROW`, `SECOND_ROW`, `IN_THIRD_ROW`), then loops through `LD_WINDOW -> WINDOW_READY -> THIRD_ROW_NEXT` for each pixel. `depth_cnt` tracks the 851 output rows before asserting `done`.

<p align="center">
  <img src="docs/Linebuffer_design.jpg" alt="Line buffer and window generator datapath and FSM" width="750"/>
</p>

### 2.2 Sobel Gradient Datapath & Controller (`Gpixel`)
Implemented in [`rtl/top_Gpixel.sv`](rtl/top_Gpixel.sv), [`rtl/dp_Gpixel.sv`](rtl/dp_Gpixel.sv), and [`rtl/cont_Gpixel.sv`](rtl/cont_Gpixel.sv) using arithmetic primitives ([`rtl/adder.sv`](rtl/adder.sv), [`rtl/2scomp.sv`](rtl/2scomp.sv), [`rtl/mul2.sv`](rtl/mul2.sv), [`rtl/mux.sv`](rtl/mux.sv)):
- **Resource Sharing (0 DSPs):** Instead of parallel multipliers/adders, `dp_Gpixel` computes $G_x$ and $G_y$ sequentially over 3 accumulation cycles (`FIRST_MUL`, `SECOND_MUL`, `THIRD_MUL`) using one 11-bit 3-input carry-save adder (`csa_3in`) and one shared two's-complement unit (`twoscomp`) per axis. Multiplication by `2` is a zero-cost left shift (concatenating `1'b0`).
- **Magnitude & Saturation:** In `CAL_G`, `twoscomp` computes $|G_x|$ and $|G_y|$ based on the sign bits of the 11-bit `Gx_reg` and `Gy_reg`, and `adder2in_clamp` sums them and saturates to `255`.
- **Throughput & Latency:** Each output pixel takes **7 clock cycles** (5 cycles in `Gpixel` + 2 cycles in `lb_and_window`), with an initial latency of **1,290 cycles** from `start` to the first `pixel_valid`.

<p align="center">
  <img src="docs/Gpixel_design.jpg" alt="Gpixel datapath and FSM" width="750"/>
</p>

<p align="center">
  <img src="docs/scheduling.png" alt="Operation scheduling for Gx and Gy" width="800"/>
</p>

---

## 3. Repository Structure

```text
Hardware-implementation-of-the-Sobel-filter/
├── rtl/                        # Synthesizable SystemVerilog RTL modules
│   ├── top.sv                  # Top-level module (Gpixel + lb_and_window)
│   ├── linebuffer.sv           # 3x640 line buffer, window register, and FSM
│   ├── top_Gpixel.sv           # Sobel gradient top wrapper
│   ├── dp_Gpixel.sv            # Resource-shared Gx/Gy datapath
│   ├── cont_Gpixel.sv          # 5-state Gpixel controller FSM
│   ├── adder.sv                # 3-input CSA and saturating 2-input adder
│   ├── 2scomp.sv               # Two's complement unit
│   ├── mul2.sv                 # Shift-based x2 unit
│   ├── mux.sv                  # 2-to-1 and 4-to-1 multiplexers
│   ├── counter.sv              # Parameterized N-bit counter
│   └── register.sv             # Registers with/without load enable
├── tb/                         # Verification files
│   ├── top_tb.sv               # Self-checking testbench with golden model & padding
│   └── sobel_checker.sv        # SystemVerilog Assertions (SVA) & cover properties
├── constrains/
│   └── top_timing.xdc          # 100 MHz clock constraint (10.00 ns period)
├── docs/                       # Architecture diagrams and schematics
├── input/
│   └── 1.png                   # Sample input image
├── results/
│   └── hardware_sobel_result.png  # Hardware Sobel output image
├── Input.py                    # Image-to-hex preprocessing script
├── Checker.py                  # Hex-to-image reconstruction & OpenCV comparison
├── .gitignore
└── README.md
```

---

## 4. How to Run (End-to-End Flow)

### Prerequisites
- **Python 3** with `pillow`, `numpy`, and `opencv-python`:
  ```bash
  pip install pillow numpy opencv-python
  ```
- **QuestaSim** (recommended for full SVA support; ModelSim does not support the concurrent SVA properties in `sobel_checker.sv`)

---

### Step 1: Generate Input Hex File (`Input.py`)
`Input.py` loads `input/..png`, converts it to 8-bit grayscale, resizes it to $640 \times 853$, and writes `image_in.hex` in the repository root (545,920 lines, one 2-digit hex pixel per line in raster order):

```bash
python Input.py
```

---

### Step 2: Run RTL Simulation & SVA (`tb/top_tb.sv` & `tb/sobel_checker.sv`)

#### How the Testbench Works
1. **Input Feeding:** `top_tb.sv` loads `image_in.hex` into `mem` via `$readmemh`. It drives `in_data = mem[addr]` and increments `addr` only when `get_in == 1`.
2. **Control & Timing:** Generates a 100 MHz clock (`CLK_PERIOD = 10` ns), deasserts `rst`, pulses `start` for one cycle, and waits for `done` to drop and return high.
3. **Output Capture & Golden Check:** Whenever `pixel_valid == 1`, `top_tb.sv` captures `pixel_out` into `interior` (542,938 pixels) and compares every pixel in real time against a built-in exact Sobel golden model (`sobel_ref`).
4. **Border Padding & Output File:** After `done` asserts, `build_full_image` places the $638 \times 851$ interior pixels back into a $640 \times 853$ frame and pads the 1-pixel border (`PAD_MODE = 2`: half of the nearest interior pixel, corners `0`), then writes `image_out.hex` (545,920 lines).

#### QuestaSim Commands
Run from the repository root:

```bash
vlib work
vlog -sv rtl/*.sv tb/sobel_checker.sv tb/top_tb.sv
vsim -c -assertdebug -voptargs=+acc work.tb_top -do "run -all; quit"
```

Expected simulation summary:
- `pixels consumed (get_in): 545920`
- `valid outputs captured: 542938`
- `first valid pixel after start: 1290 cycles`
- `average cycles per output pixel: 7`
- `interior mismatches vs golden: 0`
- `assertion failures = 0`

*(Optional) To verify that the SVA suite catches timing bugs that data-only golden checks miss, compile with `+define+INJECT_LAT_BUG` to delay `pixel_valid` by 1 cycle in `rtl/cont_Gpixel.sv`:*
```bash
vlog -sv +define+INJECT_LAT_BUG rtl/*.sv tb/sobel_checker.sv tb/top_tb.sv
vsim -c -assertdebug -voptargs=+acc work.tb_top +SVA_STOP_AFTER=10 -do "run -all; quit"
```

---

### Step 3: Reconstruct Output Image & Compare with OpenCV (`Checker.py`)
`Checker.py` reads `image_out.hex`, reshapes the $640 \times 853$ pixels, saves the result to `results/hardware_sobel_result.png`, and compares it against an OpenCV `cv2.Sobel` reference on `input/1.png`:

```bash
python Checker.py
```

- **Measured Mean Error:** `0.05` (with `0` mismatches on all 542,938 interior RTL pixels; the small mean error comes solely from border-padding differences).

| Input Image (`input/1.png`) | Hardware Output (`results/1_hardware_sobel_result.png`) |
| :---: | :---: |
| <img src="input/1.png" alt="Input image" width="320"/> | <img src="results/1_hardware_sobel_result.png" alt="Hardware Sobel output" width="320"/> |

---

## 5. Assertion-Based Verification (SVA)

[`tb/sobel_checker.sv`](tb/sobel_checker.sv) instantiates **21 concurrent assertions** and **5 cover properties** covering five verification categories:
- **Reset Behavior (`a_reset_state`):** Ensures `pixel_valid`, `get_in`, `read_pixel`, `window_ready`, and `pixel_out` clear while `done` asserts during reset.
- **Output Validity & X/Z Checks (`a_valid_known`, `a_data_known_when_valid`, `a_no_valid_too_early`, `a_valid_count_limit`, `a_valid_not_idle`, `a_valid_pulse_spacing`):** Verifies no unknown states, exact 7-cycle output spacing, and valid-pixel bounds.
- **Datapath Latency (`a_latency_fwd`, `a_latency_bwd`, `a_first_valid`, `a_calc_latency`, `a_valid_after_read`, `a_valid_only_after_read`):** Verifies the exact 7-cycle end-to-end latency, 4-cycle `Gpixel` calculation latency, and 1,290-cycle startup latency.
- **Output Range & Saturation (`a_range_saturation`):** Confirms `pixel_out` clamps to `255` whenever $|G_x| + |G_y| > 255$.
- **Control & Handshake Protocol (`a_start_response`, `a_fill_phase`, `a_getin_only_when_busy`, `a_no_getin_while_window`, `a_read_needs_window`, `a_window_drops_after_read`, `a_done_after_all`):** Verifies the initial 1,283-cycle fill phase, `window_ready` / `read_pixel` handshaking, and total pixel counts upon `done`.

---

## 6. FPGA Synthesis & Implementation Results (Vivado)

Synthesized and implemented in **Xilinx Vivado** for **`xc7z020clg400-1`** (Zynq-7020) with a **100 MHz** clock constraint (`create_clock -period 10.00 [get_ports clk]` in [`constrains/top_timing.xdc`](constrains/top_timing.xdc)).

### Resource Utilization (Post-Implementation)

| Resource | Used | Available | Utilization |
| :--- | :---: | :---: | :---: |
| **LUT** | 17,819 | 53,200 | 33.49% |
| **Flip-Flop** | 15,781 | 106,400 | 14.83% |
| **BRAM** | 0 | 140 | 0.00% |
| **DSP** | 0 | 220 | 0.00% |
| **IO** | 22 | 125 | 17.60% |
| **Slices** | 7,802 | 13,300 | 58.66% |
| **BUFG** | 1 | 32 | 3.13% |

### Timing & Power Summary

| Metric | Value |
| :--- | :--- |
| **Target Clock** | 100 MHz (10.000 ns) |
| **WNS (Setup)** | +1.008 ns |
| **TNS** | 0.000 ns (0 failing endpoints) |
| **WHS (Hold)** | +0.035 ns |
| **Estimated $F_{\max}$** | ~111.2 MHz ($T_{\min} = T_{\text{clk}} - \text{WNS} = 8.992\text{ ns}$) |
| **Timing Status** | All user-specified timing constraints met |
| **Estimated Total Power** | 0.440 W (0.331 W dynamic, 0.109 W static) |

> **Architecture & Optimization Note:**  
> Because the $3 \times 640$ line buffer is implemented as a plain register array with wide 640:1 read multiplexers rather than Block RAM, `lb_and_window` accounts for ~99.5% of design cells, ~88% of dynamic power (`0.292 W` out of `0.331 W`), and the critical timing path (78.1% routing delay). Mapping the line buffer to hardware **BRAM** (or SRL/shift-register RAM) would drastically reduce LUT, Flip-Flop, Slice, and dynamic power usage while improving routing and achievable clock frequency.
