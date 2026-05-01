Respberry-Pi-Learning-blog
The record of the process of learning Respberry Pi

Problem1.When directly connected via an Ethernet cable, the green light on the network port does not light up.

```markdown  
  # Solution process:
    1. Check the power connection.
    2. Check the status of each network port on the computer via the Control Panel (found that only the Wi-Fi connection is active).
    3. Replace the Ethernet cable (still no effect).
    4. Use a card reader to check the status of the SD card, download Raspberry Pi Imager, and re-flash the card reader (also be sure to enable SSH access).
    5. After reinserting the SD card, it works properly.
```
