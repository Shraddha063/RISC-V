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

## 7. Design Explanation and Working Principle

### 7.1 Preloaded Memory Word

The implementation uses a preloaded 32-bit memory word:

```verilog
$mem_word[31:0] = 32'h80CC2211;
```

The word contains four 8-bit bytes. Since the data is stored in little-endian order, the least-significant byte occupies the lowest byte address.

| Byte Address | Data |
|---|---|
| `0x10` | `0x11` |
| `0x11` | `0x22` |
| `0x12` | `0xCC` |
| `0x13` | `0x80` |

### 7.2 Word Index and Byte Offset

A 32-bit word occupies four consecutive byte addresses. The address is divided into:

- **Word index (`address[31:2]`):** Identifies the 32-bit word.
- **Byte offset (`address[1:0]`):** Identifies the individual byte within that word.

For the four consecutive byte addresses, the address breakdown is:

| Byte Address | Word Index | Byte Offset |
|---|---:|---|
| `0x10` | 4 | `00` |
| `0x11` | 4 | `01` |
| `0x12` | 4 | `10` |
| `0x13` | 4 | `11` |

The word index remains constant at `4`, while the two least-significant address bits change to select the four different bytes.

### 7.3 Byte Selection Logic

The two-bit byte offset controls a four-way multiplexer that selects one of the four bytes from the preloaded memory word.

| Byte Offset | Selected Data |
|---|---|
| `00` | `$mem_word[7:0]` = `0x11` |
| `01` | `$mem_word[15:8]` = `0x22` |
| `10` | `$mem_word[23:16]` = `0xCC` |
| `11` | `$mem_word[31:24]` = `0x80` |

The selected byte changes according to the byte offset, while the original 32-bit memory word remains unchanged.

### 7.4 Zero-Extension

LBU (Load Byte Unsigned) loads an 8-bit value and extends it to 32 bits by filling the upper 24 bits with zeros.

The zero-extension operation is implemented using:

```verilog
$lbu_result[31:0] = {24'b0, $selected_byte};
```

The resulting values are:

| Selected Byte | 32-bit LBU Result |
|---|---|
| `0x11` | `0x00000011` |
| `0x22` | `0x00000022` |
| `0xCC` | `0x000000CC` |
| `0x80` | `0x00000080` |

**Why does the final result equal 128?**

For the fourth byte, the selected value is `0x80`.

```text
Selected byte : 8'h80
LBU result    : 32'h00000080
Decimal value : 128
```

Hexadecimal `0x80` represents decimal 128. Since LBU performs an unsigned load, the upper 24 bits are filled with zeros rather than sign-extended.

Thus, the final result is `0x00000080`, not `0xFFFFFF80`.

### 7.5 Simulation and Waveform Analysis

The Makerchip simulation waveform demonstrates the operation of the LBU datapath.

The following signals are used to observe and verify the implementation:

| Signal | Function |
|---|---|
| `$count` | Generates the sequence of byte offsets. |
| `$byte_addr` | Generates consecutive byte addresses starting at `0x10`. |
| `$byte_offset` | Selects the byte within the 32-bit word. |
| `$word_index` | Identifies the memory word and remains fixed at `4`. |
| `$mem_word` | Holds the preloaded value `0x80CC2211`. |
| `$selected_byte` | Represents the selected 8-bit byte. |
| `$lbu_result` | Contains the zero-extended 32-bit result. |
| `$expected` | Holds the expected output for each byte offset. |
| `$match` | Indicates whether the actual output matches the expected value. |

The waveform confirms the following sequence:

| Offset | Selected Byte | LBU Result |
|---|---|---|
| `00` | `0x11` | `0x00000011` |
| `01` | `0x22` | `0x00000022` |
| `10` | `0xCC` | `0x000000CC` |
| `11` | `0x80` | `0x00000080` |

The simulation completed successfully, confirming the expected byte-selection and zero-extension behavior.

### 7.6 Conclusion

The TL-Verilog implementation successfully demonstrates the LBU datapath using a preloaded 32-bit memory word.

The four bytes are accessed using consecutive byte addresses. The word index remains fixed, while address bits `[1:0]` determine which byte is selected. Each selected byte is correctly zero-extended to 32 bits.

The final byte, `0x80`, produces `0x00000080`, corresponding to the unsigned decimal value `128`.

The simulation waveform verifies the correct operation for all four byte offsets.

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
