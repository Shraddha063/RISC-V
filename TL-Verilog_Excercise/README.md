# TL-Verilog Implementation of LBU (Load Byte Unsigned)

This directory contains the post-MYTH TL-Verilog exercise for
implementing **LBU (Load Byte Unsigned)** with byte selection and
zero-extension.

> This is a task directory intended to be added to the existing RISC-V
> MYTH workshop repository. It is not a separate repository.

## 1. Objective

Implement the byte-selection portion of an LBU datapath. A 32-bit word,
`0x80CC2211`, is preloaded at byte address `0x10`. The design accesses
the four byte offsets (`0`, `1`, `2`, and `3`), selects the
corresponding byte, and zero-extends it to 32 bits.

The expected outputs are:

  -----------------------------------------------------------------------
  Byte address               Offset      Selected byte  32-bit LBU result
                   (`address[1:0]`)                    
  -------------- ------------------ ------------------ ------------------
  `0x10`                       `00`             `0x11`       `0x00000011`

  `0x11`                       `01`             `0x22`       `0x00000022`

  `0x12`                       `10`             `0xCC`       `0x000000CC`

  `0x13`                       `11`             `0x80`       `0x00000080`
  -----------------------------------------------------------------------

## 2. Memory layout and byte ordering

The preloaded 32-bit word is:

``` text
0x80CC2211
```

In little-endian byte-address order, the lowest byte address contains
the least-significant byte:

  Byte address     Byte stored
  -------------- -------------
  `0x10`                `0x11`
  `0x11`                `0x22`
  `0x12`                `0xCC`
  `0x13`                `0x80`

The 32-bit word occupies one aligned word location. Its word index is
calculated using `address[31:2]`. The two least-significant address
bits, `address[1:0]`, select a byte within that word.

## 3. Datapath operation

The implementation performs these steps:

1.  A 2-bit counter generates byte offsets `0`, `1`, `2`, and `3`.
2.  The byte address is generated from the base address `0x10` plus the
    offset.
3.  The word index is calculated from `byte_addr[31:2]`. It remains `4`
    for all four byte addresses.
4.  A 4-to-1 selection operation chooses one byte from the fixed 32-bit
    word:
    -   offset `00` selects `mem_word[7:0]`;
    -   offset `01` selects `mem_word[15:8]`;
    -   offset `10` selects `mem_word[23:16]`;
    -   offset `11` selects `mem_word[31:24]`.
5.  The selected byte is zero-extended to 32 bits by concatenating 24
    zero bits with the 8-bit byte.
6.  The result is compared with the expected value.

### Zero-extension

For LBU, the selected byte is treated as an **unsigned** value. The
upper 24 bits of the 32-bit result are therefore filled with zeros:

``` text
lbu_result = {24'b0, selected_byte}
```

For the final byte:

``` text
selected_byte = 8'h80
lbu_result    = 32'h00000080
```

`0x80` is `128` in decimal. It is not sign-extended to `0xFFFFFF80`;
that would be the sign-extension behavior associated with a signed byte
load (LB).

## 4. TL-Verilog implementation

The following is the implementation used for this exercise. Keep the
three-space TL-Verilog indentation convention when editing the source.

``` text
\m4_TLV_version 1d: tl-x.org

\SV
   m4_makerchip_module

\TLV
   // Counter cycles through four byte offsets.
   $count[1:0] = *reset ? 2'b00 : (>>1$count[1:0] + 1);

   // Byte offset.
   $byte_offset[1:0] = $count[1:0];

   // Byte address.
   $byte_addr[31:0] = 32'h00000010 + $byte_offset;

   // Word index.
   $word_index[29:0] = $byte_addr[31:2];

   // Preloaded memory word.
   $mem_word[31:0] = 32'h80CC2211;

   // Select byte.
   $selected_byte[7:0] =
      ($byte_offset == 2'b00) ? $mem_word[7:0] :
      ($byte_offset == 2'b01) ? $mem_word[15:8] :
      ($byte_offset == 2'b10) ? $mem_word[23:16] :
                                $mem_word[31:24];

   // Zero extension.
   $lbu_result[31:0] = {24'b0, $selected_byte};

   // Expected values.
   $expected[31:0] =
      ($byte_offset == 2'b00) ? 32'h00000011 :
      ($byte_offset == 2'b01) ? 32'h00000022 :
      ($byte_offset == 2'b10) ? 32'h000000CC :
                                32'h00000080;

   // Check both the loaded value and the fixed word index.
   $match = ($lbu_result == $expected) && ($word_index == 30'd4);

   *passed = *cyc_cnt > 15;
   *failed = !$match;

\SV
   endmodule
```

## 5. Architecture diagram

The generated Makerchip/SandPiper diagram shows the main datapath
blocks:

-   `$count` generates the sequence of byte offsets.
-   `$byte_offset` drives byte selection.
-   `$byte_addr` generates the byte address.
-   `$word_index` identifies the containing 32-bit word.
-   `$mem_word` supplies the preloaded data.
-   `$selected_byte` contains the selected 8-bit value.
-   `$lbu_result` contains the zero-extended 32-bit result.
-   `$expected` and `$match` provide the comparison logic.

![Generated TL-Verilog architecture
diagram](images/lbu_architecture.png)

## 6. Simulation waveform and verification

The Makerchip waveform demonstrates the changing byte offset and address
while the word index remains constant.

The key signals to inspect are:

  -----------------------------------------------------------------------
  Signal                              Expected behavior
  ----------------------------------- -----------------------------------
  `byte_addr`                         `0x10`, `0x11`, `0x12`, `0x13`
                                      repeatedly

  `byte_offset`                       `0`, `1`, `2`, `3` repeatedly

  `count`                             Cycles through the four offsets

  `word_index`                        Remains `4`

  `mem_word`                          Remains `0x80CC2211`

  `selected_byte`                     `0x11`, `0x22`, `0xCC`, `0x80`

  `lbu_result`                        `0x00000011`, `0x00000022`,
                                      `0x000000CC`, `0x00000080`

  `match`                             Asserted for the expected values

  `failed`                            Remains deasserted during the
                                      successful run
  -----------------------------------------------------------------------

![Makerchip simulation waveform](images/lbu_waveform.png)

The recorded run completed with the simulator reporting:

``` text
Simulation PASSED!!!
Simulation succeeded
```

SandPiper also reported unused-signal warnings in an earlier run, before
the word-index and match checks were connected to the verification
logic. Warnings should not be confused with compilation errors. The
final source above includes the word-index check in `$match` and
connects `$failed` to the comparison result.

## 7. What to demonstrate in the video

The demo should explain the design and show the actual Makerchip
simulation. A suggested recording sequence is below.

### Part 1 --- Introduce the exercise

-   State that this is a TL-Verilog implementation of LBU (Load Byte
    Unsigned), completed after the RISC-V MYTH workshop task.
-   Explain that the objective is to select one byte from a 32-bit word
    and zero-extend it to 32 bits.

### Part 2 --- Show the preloaded word

-   Show `$mem_word = 32'h80CC2211` in the source or waveform.
-   Explain the little-endian byte order:
    -   address `0x10` contains `0x11`;
    -   address `0x11` contains `0x22`;
    -   address `0x12` contains `0xCC`;
    -   address `0x13` contains `0x80`.

### Part 3 --- Explain word index and byte offset

Show `$byte_addr`, `$byte_offset`, and `$word_index` in the waveform.

Explain:

-   `address[31:2]` identifies the 32-bit word.
-   `address[1:0]` selects the byte within that word.
-   The byte addresses change from `0x10` through `0x13`.
-   The word index remains fixed at `4`, because all four byte addresses
    belong to the same aligned 32-bit word.

This is the central point the exercise asks you to demonstrate: **the
word index stays fixed while the two least-significant address bits
select the four different bytes.**

### Part 4 --- Show byte selection

Point to `$selected_byte` in the waveform and show the sequence:

``` text
0x11 -> 0x22 -> 0xCC -> 0x80
```

Explain that the two-bit byte offset controls the four-way
byte-selection logic.

### Part 5 --- Explain zero-extension and why the final result is 128

Show `$lbu_result` and explain that LBU is unsigned, so the selected
byte is concatenated with 24 zero bits.

For the last offset:

``` text
selected_byte = 8'h80
lbu_result    = 32'h00000080
```

Explain that hexadecimal `0x80` equals decimal `128`. Since this is an
unsigned load, the upper 24 bits are zeros. It is not sign-extended.

### Part 6 --- Show verification

-   Show `$expected` alongside `$lbu_result`.
-   Show `$match` asserted.
-   Show that `$word_index` stays at `4`.
-   Show the simulator's successful completion message:
    `Simulation PASSED!!!`.

### Suggested closing statement

"The LBU datapath successfully selects all four bytes from the preloaded
32-bit word. The word index remains constant at 4, while address bits
`[1:0]` select each byte. Every selected byte is zero-extended to 32
bits. The final byte, `0x80`, therefore produces `0x00000080`, which is
decimal 128."

## 8. Files in this directory

``` text
lbu_byte_selection/
├── README.md
└── images/
    ├── lbu_architecture.png
    └── lbu_waveform.png
```

The screenshots are embedded in this README using relative paths, so
they will display when the directory is committed inside the existing
GitHub repository.

## 9. Scope note

This exercise demonstrates the LBU byte-selection and zero-extension
datapath with a fixed preloaded word and a generated sequence of byte
addresses. It is a standalone exercise directory within the existing
MYTH repository; it does not claim that the complete MYTH processor's
instruction decoder, register file, or memory interface has been
modified to execute an LBU instruction.
