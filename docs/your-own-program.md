<!-- SPDX-License-Identifier: MIT -->
# 4. Compiling and Flashing Your Own C or Rust Program

The examples in this repo show the flow; this page shows how to build and load
**your own** code. Pick the route that matches your language:

| Route | Language | SDK | Status |
| --- | --- | --- | --- |
| A | C | [armstrongsubero/dabao-sdk](https://github.com/armstrongsubero/dabao-sdk) | Maintained; 60+ examples, drivers for GPIO, UART, SPI, I2C, PWM, ADC, timers, IRQ, BIO, RRAM, AES, SHA, TRNG, PKE, ECDSA/Ed25519 |
| B1 | Rust | [betrusted-io/xous-core](https://github.com/betrusted-io/xous-core) bare-metal target | Maintained; matches current bootloaders |
| B2 | Rust (C via FFI) | [samblenny/baochip-sdk](https://github.com/samblenny/baochip-sdk) | Archived read-only by its author (May 2026); small and easy to read; see [the start-address note](#b2-rust-with-baochip-sdk) |

All routes end the same way: an ELF is turned into a flat binary, signed with a
768-byte ed25519ph signature block (developer key), packed as a UF2 for load
address `0x60060000`, and loaded by the boot1 bootloader.

---

## A. C with dabao-sdk

### Toolchain

- xPack `riscv-none-elf-gcc` 15.2.0 from
  [xpack-dev-tools releases](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases).
  Extract it into the SDK root, or put its `bin/` on `PATH`. The build script
  looks for `riscv-none-elf-gcc` only; Debian's `riscv64-unknown-elf-gcc` is
  not picked up.
- Python 3 with `pip install pyserial pure25519`.

### 1. Create the program

```bash
git clone https://github.com/armstrongsubero/dabao-sdk.git && cd dabao-sdk
mkdir examples/my_app
```

`examples/my_app/my_app.c`:

```c
#include "bao.h"

int main(void)
{
    bao_init();                       /* clears boot1 events, UART2 at 115200, tick timer */
    mini_printf("my_app running\r\n");

    gpio_init(GPIO_PORT_B, 1);        /* LED on PB1, header pin 29 */
    gpio_set_dir(GPIO_PORT_B, 1, true);

    while (1) {
        gpio_toggle(GPIO_PORT_B, 1);
        delay_ms(500);
    }
}
```

### 2. Compile

```bash
./bao_flash.sh build my_app          # Windows: bao_flash build my_app
```

| Step | What happens |
| --- | --- |
| 0. Address check | `tools/audit_addresses.py` refuses source that names a boot-chain or security register address |
| 1. Startup | `src/runtime/crt0.S`: masks interrupts, sets stacks, zeroes `.bss`, copies `.data`, calls `main()` |
| 2. SDK | Every driver in `src/` is compiled |
| 3. Your code | The first `.c` file in `examples/my_app/` is compiled |
| 4. Link, sign, pack | Linked with `bao1x.ld`, converted to `.bin`, signed and packed by `tools/sign_and_uf2.py` |

Flags: `-march=rv32imac_zicsr_zifencei -mabi=ilp32 -Os -ffreestanding -nostdlib`.
Output: `build/my_app.elf`, `build/my_app.bin`, `build/my_app.uf2`.

### 3. Flash

Press **RESET** to enter the boot1 prompt, then send the image over the
board's own USB serial port:

```bash
./bao_flash.sh flash /dev/ttyACM0 my_app               # macOS: /dev/tty.usbmodem*, Windows: COM9
./bao_flash.sh flash /dev/ttyACM0 my_app --persistent  # run on every reset and power-up
./bao_flash.sh run   /dev/ttyACM0 my_app               # build + flash in one step
```

Or copy `build/my_app.uf2` to the `BAOCHIP` drive, unmount it, and press **PROG**.

### 4. Check it runs

Open the UART console (adapter RX to PB14, TX to PB13) at **115200 baud** —
`bao_init()` switches UART2 from the bootloader's 1 Mbaud to 115200.

### Limits

- **One source file per program**: the script compiles only the first `.c` in
  the folder. Put shared code in headers, or extend `SDK_SRCS` in `bao_flash.sh`.
- **No C library** (`-nostdlib`): use `mini_printf`, `delay_ms`, `millis` and the
  SDK's `memcpy`/`memset`. There is no `malloc` or `printf`.
- **1,047,296 bytes of program space** (`0x60060300`–`0x60160000`); the link
  fails with a clear message if the image is larger.
- **DMA buffers must be in IFRAM**: mark your own with
  `__attribute__((section(".dma_buffers")))`. The SDK drivers already do.
- **Never write raw register addresses from the datasheet into code.** A read of
  the RRAM controller at `0x40000000` has destroyed a board; that is why the
  address check exists.
- Optional sandbox: `BAO_MMU=1 ./bao_flash.sh build my_app` runs `main()` in
  supervisor mode under a page table, so a stray write cannot reach the boot chain.

---

## B1. Rust with the xous-core bare-metal target

The bare-metal image is `no_std` with `alloc` set up, the `bao1x-hal`, a USB
serial console and a small command prompt. Your code goes into this crate.

```bash
git clone https://github.com/betrusted-io/xous-core.git && cd xous-core
rustup target add riscv32imac-unknown-none-elf

# edit baremetal/src/main.rs (main loop) or baremetal/src/repl.rs (console commands)

cargo xtask bao1x-baremetal-dabao
```

`cargo xtask` compiles, links with `baremetal/src/platform/bao1x/link.x`, signs
with the developer key and writes a `.uf2` under
`target/riscv32imac-unknown-none-elf/release/`. It also sets the image start in
`link.x` to `0x60060400`, which is where current bootloaders jump.

Flash it through the `BAOCHIP` drive, then press **PROG**.

---

## B2. Rust with baochip-sdk

> **Start address on current bootloaders.** baochip-sdk places `_start` at
> `0x60060300`. boot1 builds after the 15 August 2026 boot-header fix jump to
> `0x60060400` (as xous-core and dabao-sdk now expect), so an unchanged
> baochip-sdk image is likely not to start on them. Check your bootloader with
> `audit` at the boot1 prompt. To use baochip-sdk on a newer bootloader, change
> `link.x` so a jump to `_start` sits at `0x60060300` and `_start` sits at
> `0x60060400`, as dabao-sdk's `bao1x.ld` and `crt0.S` do.

Each program is one file in `examples/`:

```rust
// examples/my_app.rs
#![no_std]
#![no_main]
extern crate baochip_sdk;
use baochip_sdk::{gpio, log, sleep, ticktimer};
use gpio::{AF, GpioPin};

#[unsafe(no_mangle)]
pub extern "C" fn main() -> ! {          // the SDK's _start calls this after init
    // GpioPin is not Copy, so name the pin at each call, as the SDK examples do
    gpio::set_alternate_function(GpioPin::PortB(gpio::PB12), AF::AF0);
    gpio::enable_output(GpioPin::PortB(gpio::PB12));
    loop {
        gpio::toggle(GpioPin::PortB(gpio::PB12));
        log!("tick {}\r\n", ticktimer::millis());
        sleep(500);                          // also services UART DMA
    }
}
```

Compile, sign and pack by hand (this is what each `make` target does):

```bash
cargo build --example my_app
ELF=target/riscv32imac-unknown-none-elf/debug/examples/my_app
llvm-objcopy -O binary $ELF $ELF.bin     # or rust-objcopy
python3 signer.py  $ELF.bin $ELF.img     # adds the 768-byte signature block
python3 uf2ify.py  $ELF.img $ELF.uf2     # load address 0x60060000, family 0xa7d76373
cp $ELF.uf2 /media/$USER/BAOCHIP && sync && umount /media/$USER/BAOCHIP   # then press PROG
```

Notes:

- `signer.py` needs the **libsodium** system library
  (`sudo apt install libsodium-dev`, or `brew install libsodium`). Without it
  signing stops with `libsodium.so: cannot open shared object file`.
- The Makefile hard-codes the LLVM tool path for x86-64 Linux; on macOS or ARM
  hosts run the commands above instead of `make`.
- C code can link against the Rust drivers (`make hello_c`), but the FFI exposes
  only UART and timer calls (`dbs_*` in `baochip_sdk.h`) and Rust owns start-up.
  For C-first work, use route A.

---

## Run modes and recovery

| Mode | On RESET | Use it for |
| --- | --- | --- |
| Development (default, bootwait on) | Returns to the boot1 prompt, ready to reflash | Edit–build–flash loops |
| Persistent (`--persistent` in dabao-sdk) | Runs the application on every reset and power-up | Soak tests, demos |

If an application stops the board reaching boot1: hold **PROG**, press and
release **RESET**, wait one second, release **PROG**.

## Debugging

JTAG exists in the RTL but is **not bonded out**, so there is no SWD/JTAG
header. Debug with UART prints, panic and trap messages, and GPIO toggles on a
logic analyser.

## Signing keys

All routes sign with the published upstream developer key, so evaluation
boards accept your images from day one. Because that private key is public, a
developer-signed image proves nothing about who built it. Running `lockdown` at
the boot1 prompt permanently revokes the developer key; do not run it on
boards you want to keep using for development.
