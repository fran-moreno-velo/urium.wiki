![head](https://github.com/fran-moreno-velo/urium/blob/main/wiki/head.jpg)

# Lecture 12: Backend for Linux on RISC-V

***

## Goals

* Describe the VisionFive2 board based on the RISC-V processor.
* Describe Linux system calls on RISC-V and command line argument handling.
* Describe the assembly code generation process for the RISC-V processor.
* Describe the assembly code prepared for native libraries.
* Describe the URIUM compilation process for Linux on RISC-V.

## Source code

The code for this lecture is as follows:

* [Access to code](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture12/Lecture12.rar)

## The VisionFive2 board

The definition of the RISC-V architecture as open hardware allows manufacturers to develop their products without licensing costs. One of the companies dedicated to the design and manufacture of devices based on the RISC-V architecture is [StarFive](https://www.starfivetech.com/en/). The company was founded in China in 2018 and its products include CPUs, SoCs, development boards, and supporting software. These products can be integrated into multiple devices such as tablets, personal computers, and industrial systems. One of the company's products is the [VisionFive2 development board](https:/www.starfivetech.com/en/site/boards), which we will use as a demonstrator of the URIUM compiler on a real RISC-V platform.

![VisionFive2](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture12/VisionFive2_board.png)

VisionFive2 is a high-performance RISC-V single-board computer (SBC). The board features an integrated GPU, making it an attractive solution for multimedia applications. It also features a wide range of input/output ports (4 USB ports, 2 Ethernet ports, HDMI port, stereo audio) and memory (MicroSD port, eMMC storage slot, M2 NVME slot). At the heart of the board is StarFive's JH7110 processor, which contains four 64-bit RISC-V cores. This processor uses the RV64GC ISA architecture, that is, the 64-bit basic instruction set with integer multiplication and division, atomic instructions, a floating-point unit for single and double data types, and compressed instructions.

![VisionFive2](https://github.com/fran-moreno-velo/urium/blob/main/wiki/lecture12/VisionFive2_description.png)


