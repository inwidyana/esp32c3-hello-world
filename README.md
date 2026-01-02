# Background
> Sample rust project to test flashing custom firmware on ESP32-C3

## Running
1. Hold down boot button
2. Plug into usb
3. Run on WSL:
```bash
sudo usermod -a -G dialout $USER
```
4. Shutdown wsl with:
```bash
wsl --shutdown
```
5. Start wsl again by opening vs code or terminal to WSL
6. Run on powershell:
```bash
usbipd list
```
7. Find `USB Serial Device (COM5), USB JTAG/serial debug unit` on produced list and run on powershell:
```bash
usbipd bind --busid {bus_id}
usbipd attach --wsl --busid {bus_id}
```
8. Build the project:
```bash
cargo run --release
```
