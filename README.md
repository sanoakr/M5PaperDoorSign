# M5Paper Door Sign

[日本語](./README.ja.md) | English

A PlatformIO project that turns [M5Paper](https://docs.m5stack.com/en/core/m5paper) into a wireless door sign. Upload an image from your smartphone via Wi-Fi and display it on the e-ink screen.

## How It Works

1. Copy `form.html` and `wifi.txt` (with your SSID/password) to the microSD card
2. Power on M5Paper — it connects to Wi-Fi and shows a QR code
3. Scan the QR code with your smartphone
4. Select an image and tap Upload
5. The image appears on the e-ink display; M5Paper shuts down automatically (e-ink retains the image without power)

## Requirements

- [M5Paper](https://docs.m5stack.com/en/core/m5paper) (ESP32-based e-ink device)
- PlatformIO
- Libraries: [M5EPD](https://github.com/m5stack/M5EPD)

## Build & Flash

```fish
pio run --target upload
```

## Configuration

Edit `wifi.txt` on the microSD card:

```
SSID
password
```

## References

- Based on [SimpleAirPaper](https://github.com/k-natori/SimpleAirPaper) by k-natori
- [M5EPD Library](https://github.com/m5stack/M5EPD)

## License

MIT
