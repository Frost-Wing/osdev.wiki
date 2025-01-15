### Prerequisites
#### Packages
- For Debian based OS (Ubuntu, Pop_OS, Kali, etc.)
    ```bash
    sudo apt install -y make bison flex texinfo nasm mtools wget tar binutils build-essential doxygen git jq curl qemu-system-x86 xorriso
    ```
- For Arch based OS (Arch, Manjaro etc.)
    ```bash
    sudo pacman -S make bison flex texinfo nasm mtools wget tar binutils base-devel doxygen git jq curl qemu qemu-system-x86 xorriso
    ```
---
### Building FrostWing

1. **Clone this repository to your local machine**
    ```bash
    git clone https://github.com/pradosh-arduino/FrostWing
    ```
2. **Change into the FrostWing directory:**
    ```bash
    cd FrostWing
    ```
3. **Install the bootloader**
    - Latest Version of [Limine Bootloader](https://github.com/limine-bootloader/limine)
         ```bash
         git clone https://github.com/limine-bootloader/limine.git --branch=v6.x-branch-binary --depth=1
         ```
    - Compile the Limine bootloader
         ```bash
         make -C limine
         ```

4. **Build FrostWing for your target architecture:**
- For x86_64:
    ```bash
    make -C source
    make
    ```
- For aarch64 (ARM64):
    ```bash
    make -C source ARCH="aarch64"
    make
    ```
- For riscv64 (RISC-V):
    ```bash
    make -C source ARCH="riscv64"
    make
    ```
5. (Optional - Recommened) To use custom cross compiler:
    ```bash
    make -C source ARCH="xx" CC="xx" LD="xx"
    make
    ```
> [!NOTE]
> A suitable cross-compiler for your target architecture (x86_64, ARM64, or RISC-V) is always recommended but the os is never tested with a cross-compiler and therefore it is optional

---

### Quick building the OS
If you quickly need to clean, compile, build-iso and test run it with QEMU all together. You can run:
```
make everything
```