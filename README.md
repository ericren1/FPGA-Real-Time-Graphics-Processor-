# FPGA Real-Time VGA Graphics Processor

A hardware-based, two-player video game processor designed in VHDL and implemented on a Xilinx Spartan-3E FPGA as part of the **COE 758 – Digital Systems Engineering** course.

The project explores real-time graphics generation, digital signal timing, hardware-based collision detection, and FPGA peripheral interfacing.

## Overview

The system generates a 640×480 VGA video signal using dedicated digital logic. Graphics are rendered directly from pixel coordinates and object positions without requiring a framebuffer or software-based graphics processing.

Independent hardware modules manage VGA synchronization, pixel generation, player movement, collision detection, and game state updates.

## Technical Specifications

| Parameter | Specification |
|---|---|
| Hardware Description Language | VHDL |
| FPGA | Xilinx Spartan-3E XC3S500E |
| Development Environment | Xilinx ISE |
| Simulation Environment | ISim |
| Input Clock | 50 MHz |
| Pixel Clock | 25 MHz |
| Display Resolution | 640 × 480 |
| Refresh Rate | ~59.52 Hz |
| Colour Depth | 24-bit RGB |
| Rendering Architecture | Framebuffer-Free |
| Display Interface | VGA |
| Player Inputs | 4 Hardware Switches |

## Features

- Real-time VGA signal generation
- Hardware-based graphics rendering
- Two-player interactive controls
- Frame-synchronized object movement
- Paddle and boundary collision detection
- Automatic ball reset and goal detection
- RGB colour generation and display blanking
- Self-checking VHDL timing testbench

## System Architecture

The design follows a modular RTL architecture, separating video timing, rendering, input processing, and game logic into independent hardware components.

| Module | Function |
|---|---|
| `top_level.vhd` | Integrates all hardware modules and external interfaces |
| `game_pkg.vhd` | Defines timing parameters, object dimensions, and game constants |
| `clock_divider.vhd` | Generates the 25 MHz pixel clock from the 50 MHz input |
| `vga_timing.vhd` | Generates synchronization signals and pixel coordinates |
| `vga_renderer.vhd` | Generates RGB pixel values and renders game objects |
| `paddles.vhd` | Processes player inputs and controls paddle movement |
| `ball.vhd` | Handles ball movement, collision detection, and goal events |
| `tb_top_level.vhd` | Verifies VGA synchronization timing through simulation |
| `mapping.ucf` | Defines FPGA pin assignments and clock constraints |

## VGA Signal Generation

The VGA controller uses horizontal and vertical counters to generate synchronization signals and determine the current pixel position.

### Horizontal Timing

| Parameter | Pixel Clock Cycles |
|---|---:|
| Active Display | 640 |
| Front Porch | 16 |
| Sync Pulse | 96 |
| Back Porch | 48 |
| Total | 800 |

### Vertical Timing

| Parameter | Lines |
|---|---:|
| Active Display | 480 |
| Front Porch | 10 |
| Sync Pulse | 2 |
| Back Porch | 33 |
| Total | 525 |

### Display Timing Calculations

- Pixel Clock = 25 MHz
- Horizontal Frequency = 25 MHz / 800 = 31.25 kHz
- Vertical Refresh Rate = 25 MHz / (800 × 525) ≈ 59.52 Hz
- Frame Period = 16.8 ms

## Graphics Rendering

The rendering engine generates pixel colours in real time by comparing the current horizontal and vertical pixel coordinates against the boundaries of each graphical object.

This architecture eliminates the need to store complete video frames in memory.

The renderer supports:

- Dynamic ball positioning
- Independent player paddles
- Static field boundaries
- Dashed centre line
- Goal openings
- Priority-based object rendering
- Horizontal and vertical blanking

Each pixel is represented using three 8-bit colour channels, producing a 24-bit RGB output.

## Game Logic

### Player Movement

Each player controls a paddle using dedicated FPGA switches. Movement is synchronized with the display frame rate and constrained within the playing field.

| Switch | Function |
|---|---|
| SW0 | Left Paddle Up |
| SW1 | Left Paddle Down |
| SW2 | Right Paddle Up |
| SW3 | Right Paddle Down |

### Collision Detection

The ball movement module performs hardware-based collision detection against player paddles and field boundaries.

- Horizontal direction changes upon paddle collisions.
- Vertical direction changes upon upper and lower boundary collisions.
- Successful goals trigger a colour change and exit sequence.
- The ball automatically returns to the centre after leaving the display.

### Frame Synchronization

A dedicated frame tick signal updates object positions once per frame during the vertical blanking interval.

This ensures that object positions remain stable throughout each visible frame.

## Simulation and Verification

A self-checking VHDL testbench was developed to verify the timing characteristics of the VGA controller using Xilinx ISim.

Four assertions check the horizontal and vertical synchronization periods and pulse widths.

| Signal | Expected Period | Expected Pulse Width |
|---|---:|---:|
| Horizontal Sync | 32 µs | 3.84 µs |
| Vertical Sync | 16.8 ms | 64 µs |

The testbench generates a 50 MHz input clock and applies simulated player input.

### Running the Simulation

1. Create a new VHDL project in Xilinx ISE.
2. Import the VHDL source files.
3. Add `game_pkg.vhd` before the dependent modules.
4. Set `tb_top_level.vhd` as the simulation top module.
5. Run behavioural simulation for at least 40 ms.
6. Inspect the synchronization signals and assertion results.

## FPGA Resource Utilization

The original instrumented FPGA implementation produced the following post-place-and-route resource utilization.

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Slices | 535 | 4,656 | 11% |
| RAMB16 Blocks | 9 | 20 | 45% |

These figures include ChipScope debugging instrumentation from the original hardware implementation.

## Hardware Implementation

1. Create a project targeting the Xilinx Spartan-3E XC3S500E-FG320-4 FPGA.
2. Import the RTL source files and `mapping.ucf`.
3. Set `top_level.vhd` as the synthesis top module.
4. Verify the pin assignments against the target development board.
5. Run synthesis and implementation.
6. Generate the programming bitstream.
7. Program the FPGA and connect a VGA-compatible display.

The standalone source files have ChipScope instrumentation disabled to simplify project reproduction.

## Repository Structure

```text
fpga-vga-processor/
├── README.md
├── top_level.vhd
├── game_pkg.vhd
├── clock_divider.vhd
├── vga_timing.vhd
├── vga_renderer.vhd
├── paddles.vhd
├── ball.vhd
├── tb_top_level.vhd
└── mapping.ucf
```

## Tools and Technologies

- VHDL
- Xilinx ISE
- Xilinx ISim
- Xilinx Spartan-3E FPGA
- Xilinx ChipScope
- VGA
- RTL Simulation

## Engineering Concepts

- RTL Design
- FPGA Development
- Real-Time Graphics Processing
- Digital Signal Timing
- Parallel Hardware Architecture
- Sequential and Combinational Logic
- Peripheral Interfacing
- Clock Division
- Hardware Collision Detection
- Testbench Development
- Hardware Verification
