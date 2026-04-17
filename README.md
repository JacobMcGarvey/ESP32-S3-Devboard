# ESP32-S3 Devboard - Jacob McGarvey

My project is an ESP32-S3 based devboard. It has all the GPIO pins broken out onto headers, and it has USB-C programming and power.

I wanted to create this project as I want to delve into PCB production and manufacturing in the future, and I felt this was a good way to get my foot in the door. I also wanted to start developing wireless robotics projects and other electronics projects, so I figured that a devboard would be something I could use in the future.

## My Project:

<img width="1133" height="886" alt="Screenshot 2026-04-16 152120" src="https://github.com/user-attachments/assets/6a403493-e851-4236-8bba-ffe9a3246bb7" /> <img width="314" height="612" alt="Screenshot 2026-04-16 160427" src="https://github.com/user-attachments/assets/915a1b93-1ae4-47cc-9301-8e508ac26c24" />
<img width="1076" height="670" alt="image" src="https://github.com/user-attachments/assets/22bd4dc1-9796-411e-a691-d4178ba892f2" />

## BOM:
| Designator | Footprint | Qty | Value | LCSC Part # |
|---|---|---|---|---|
| BOOT1, RESET1 | SW-SMD_L3.9-W3.0-P4.45 | 2 | SW_SPST | C720477 |
| C1, C5 | 0603 | 2 | 100nF | C14663 |
| C2, C4 | 0603 | 2 | 10uF | C19702 |
| C3 | 0603 | 1 | 22uF | C59461 |
| D2 | 0603 | 1 | RED | C2286 |
| D3 | 0603 | 1 | WHITE | C2290 |
| J1 | USB-C_SMD-TYPE-C-31-M-12_1 | 1 | TYPE-C-31-M-12 | C165948 |
| R1, R2, R3, R4, R5, R6 | 0603 | 6 | 5.1K | C23186 |
| U1 | ESP32-S3-WROOM-1 | 1 | ESP32-S3-WROOM-1 | C2913202 |
| U2 | SOT-223-3_TabPin2 | 1 | LD1117S33TR_SOT223 | C20538890 |
