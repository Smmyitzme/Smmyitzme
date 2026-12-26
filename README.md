# Samuel Khawsigan

Kuala Lumpur, Malaysia · [Portfolio](https://samuel-portfolio-inky.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/samuel-khawsigan/)

I build tools for CTFs, write firmware for ESP32 badges, and run a cybersecurity lab on a mini PC. My favourite part of a lab is checking whether the logs tell the same story as the test.

## Inside my homelab

What happens when an automatic block expires and the login attempts keep coming?

I tested this in my [Proxmox homelab](https://github.com/Smmyitzme/homelab-siem-lab). Wazuh picked up repeated SSH login failures and blocked the source for three minutes. When the block expired, the attempts resumed and Wazuh blocked the source again.

[Read the detection notes](https://github.com/Smmyitzme/homelab-siem-lab/blob/main/docs/07-detection.md) · [Follow the response timeline](https://github.com/Smmyitzme/homelab-siem-lab/blob/main/docs/08-defense.md)

## Other builds

| Project | What it does | Built with |
| --- | --- | --- |
| [VpnTui](https://github.com/Smmyitzme/VpnTui) | Connects to Hack The Box or TryHackMe with one keystroke from the terminal. | Python, Textual, OpenVPN |
| [DEF CON SG badge firmware](https://github.com/Smmyitzme/DEFCONSG1BADGE-FIRMWARE) | Handles laser tag, LED animations and the LCD on an ESP32-C6 badge. | C, ESP-IDF |
| [PC Cleaner](https://github.com/Smmyitzme/pc-cleaner) | Shows what's taking up space on Windows. Every file starts on **Keep**. | Python, PySide6 |

I've also mentored teams at the [AI Smart Nation Build-a-Thon](https://samuel-portfolio-inky.vercel.app/gallery/?event=smart-nation-buildathon#buildersathon) in KL. Outside tech, I train Muay Thai.
