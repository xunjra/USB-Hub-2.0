# USB HUB

A custom Designed USB HUB with Type C as a Upstream port & 4X USB A port as downstream tried to achieve max speed on USB 2.0 ( around 480MBps) Test still pending but the goal is to get the maximum speed which can replace my current USB hub and make a proper use of my USB C port on my laptop which works ideal most of the time. 
The USB HUB core chip is SL2.1A (C6798314). 

## Bill of Materials (BOM)

| Designator | Part Number | LCSC # | Type | Qty | Ext. Price (USD) | Description |
|------------|-------------|--------|------|-----|------------------|-------------|
| C5 | [CC0603KRX7R9BB104](https://www.lcsc.com/product-detail/C14663.html) | [C14663](https://www.lcsc.com/product-detail/C14663.html) | Basic | 2 | $0.0096 | 100nF 0603 capacitor |
| C6, C7, C8, C9 | [CL21A106KAYNNNE](https://www.lcsc.com/product-detail/C15850.html) | [C15850](https://www.lcsc.com/product-detail/C15850.html) | Basic | 8 | $0.2448 | 10µF 0805 capacitor |
| USBC1 | [TYPE-C-31-M-12](https://www.lcsc.com/product-detail/C165948.html) | [C165948](https://www.lcsc.com/product-detail/C165948.html) | Extended | 2 | $0.3748 | USB Type-C connector |
| U1 | [SL2.1A](https://www.lcsc.com/product-detail/C6798314.html) | [C6798314](https://www.lcsc.com/product-detail/C6798314.html) | Extended | 2 | $0.4708 | USB 2.0 hub controller |
| R1, R2 | [0603WAF5101T5E](https://www.lcsc.com/product-detail/C23186.html) | [C23186](https://www.lcsc.com/product-detail/C23186.html) | Basic | 4 | $0.0060 | 5.1kΩ 0603 resistor |
| R3 | [0402WGF4701TCE](https://www.lcsc.com/product-detail/C25900.html) | [C25900](https://www.lcsc.com/product-detail/C25900.html) | Basic | 2 | $0.0032 | 4.7kΩ 0402 resistor |
| C1, C2, C3, C4 | [UWX1C101MCL1GB-FVH](https://www.lcsc.com/product-detail/C33129624.html) | [C33129624](https://www.lcsc.com/product-detail/C33129624.html) | Extended | 8 | $0.3024 | 100µF electrolytic capacitor |
| U2 | [SY6280AAC](https://www.lcsc.com/product-detail/C55136.html) | [C55136](https://www.lcsc.com/product-detail/C55136.html) | Extended | 5 | $0.4425 | Current-limited power switch |
| X1 | [X49SM12MSD2SC](https://www.lcsc.com/product-detail/C14871.html) | [C14871](https://www.lcsc.com/product-detail/C14871.html) | Extended | 5 | $0.5570 | 12MHz crystal |
| USB1, USB2, USB3, … | [904-131A2032S10100](https://www.lcsc.com/product-detail/C8328.html) | [C8328](https://www.lcsc.com/product-detail/C8328.html) | Extended | 9 | $0.6327 | USB Type-A connector |

**Total (10 items, JLCPCB-sourced): ≈ $3.04**

> Qty and prices reflect the JLCPCB order quantities from the assembly quote, not per-board counts

### Schematic Diagram 
<img width="2362" height="1672" alt="USB_HUB_Schematic png" src="https://github.com/user-attachments/assets/edfaa18f-6f1c-4d71-a60f-6263aaa67756" />

### BOARDVIEW
<img width="2160" height="1468" alt="PCB_PCB1_2026-11-28" src="https://github.com/user-attachments/assets/4cedaf3e-2197-44a1-b36e-af93aafcbb2e" />
<img width="2160" height="1468" alt="PCB_PCB1_2026-11-27" src="https://github.com/user-attachments/assets/0903ff76-9e18-45cd-b853-c743a593afc2" />



### RENDER 
<img width="1356" height="907" alt="Screenshot 2026-11-28 101457" src="https://github.com/user-attachments/assets/f11f3d05-8c62-413f-b5ed-25e2dd3a180c" />
