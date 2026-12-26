# MojiDesk

MojiDesk turns a weak spare PC into a second display for your laptop
over your local network — built for old hardware: a native Win32
viewer that runs on 32-bit Windows with very little RAM, no Electron,
no hardware H.264 decoding, and no cloud account.

موجی‌دسک یک کامپیوتر قدیمی و ضعیف را از طریق شبکه محلی به نمایشگر
دوم لپ‌تاپ تبدیل می‌کند؛ با برنامه بومی سبک برای ویندوز ۳۲بیتی و
بدون نیاز به حساب ابری.

> **Status:** in development. No public release yet — downloads will
> appear under [Releases](../../releases) when the first usable
> version is ready. This repository contains downloads and public
> documentation only; the source code is not published here.
>
> **وضعیت:** در حال توسعه؛ هنوز نسخه عمومی منتشر نشده است.

## How it works

- **Server** (laptop, Windows 11 x64): captures a virtual display,
  encodes only the changed tiles (hybrid JPEG/LZ4), and adapts
  quality to your network.
- **Viewer** (spare PC, Windows 10 x86): decodes and renders with
  plain GDI, sends mouse/keyboard input back, and can return its
  audio to the laptop speakers.
- Everything stays on your LAN. No internet connection, account, or
  port forwarding is required, and pairing always needs confirmation
  on both devices.

## Downloads

When a release is published, each one provides:

- `MojiDesk-Server-x64.zip` — for the laptop
- `MojiDesk-Viewer-x86.zip` — for the spare PC
- `SHA256SUMS` — verify your download before running it

Both are portable: unzip and run, no installer and no admin rights
for the app itself.

## Security

Found a vulnerability? Please report it privately — see
[SECURITY.md](SECURITY.md). Please do not attach personal files,
screenshots of your desktop, or crash reports containing personal
information to public issues.

## License

See [LICENSE](LICENSE). Third-party components keep their own
licenses; their notices are included in each download.
