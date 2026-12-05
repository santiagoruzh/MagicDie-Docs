# MagicDie — Smart BLE Wireless-Charging Dice

**Autor:** Santiago Ruz Hernández  
**Institución:** Universidad Anáhuac Querétaro — Ingeniería Mecatrónica  
**Asignatura:** Regional A | **Profesor:** Morrison Ernesto Rodríguez  
**Fecha:** Diciembre 2026  

---

## 1. Descripción General

**MagicDie** es un dado inteligente ultracompacto de **20 × 20 × 20 mm** completamente encapsulado en resina epóxica transparente, capaz de detectar su cara superior en tiempo real, transmitir el resultado vía **Bluetooth Low Energy (BLE)** en modo Beacon y recargarse de forma inalámbrica mediante el estándar **Qi**.

### Especificaciones Clave
| Parámetro | Especificación |
| :--- | :--- |
| **Dimensiones finales** | 20 × 20 × 20 mm (PCB interno de 15 × 15 mm) |
| **Microcontrolador / RF** | Renesas DA14531-00000FX2 (FCGQFN-24, BLE 5.1) |
| **Sensor de orientación** | STMicroelectronics LIS2DW12TR (Acelerómetro 3 ejes, 14-bit) |
| **Carga inalámbrica** | TI BQ51003YFPT (Receptor Qi) + Bobina TDK 12 mm (8.32 µH) |
| **Gestión de batería** | TI BQ25100YFPR (Cargador lineal configurado a 15 mA) |
| **Batería** | LiPo 501010 (3.7 V, 35 mAh) |
| **Regulación** | TI TPS7A0533PDQNT (LDO 3.3 V, ultra-low IQ) |
| **Encapsulado** | Resina Epóxica Transparente de Alto Espesor (PAC Solutions, 2:1) |

---

## 2. Arquitectura de Hardware

### 2.1 Diagrama de Bloques de Potencia
`Bobina TDK 12mm` → `BQ51003 (5V_RX)` → `BQ25100 (VBAT 4.2V)` → `Batería LiPo 35mAh` → `TPS7A0533 (3V3)` → `DA14531 (DCDC Buck 1.1V) + LIS2DW12`

### 2.2 Asignación de Pines (DA14531-00000FX2)
| Pin Físico | Puerto | Señal | Conexión / Función |
| :--- | :--- | :--- | :--- |
| **1** | `RFIOP` | Antena RF | Antena chip 2.4 GHz (`2450AT07A0100T`) vía Pi-Network |
| **3 / 4** | `XTAL32MP/M` | Reloj 32 MHz | Cristal `NX2016SA-32MHZ` (8 pF) |
| **5 / 6 / 7** | `VBAT_LOW / LX / HIGH` | DCDC Buck | Inductor apantallado `2.2 µH` (`DFE201610E-2R2M`) + Cap `10 µF` |
| **9** | `P0_10` | `SWDIO` | Header de programación `P1` (Pin 3) |
| **11** | `P0_1` | `ADC0` | Divisor resistivo `2.2 MΩ / 2.2 MΩ` + `100 nF` (Lectura VBAT) |
| **12** | `P0_2` | `SWCLK` | Header de programación `P1` (Pin 4) |
| **13** | `P0_3` | `I2C_SDA` | LIS2DW12 Pin 4 (Pull-up `4.7 kΩ` a 3.3 V) |
| **14** | `P0_4` | `I2C_SCL` | LIS2DW12 Pin 1 (Pull-up `4.7 kΩ` a 3.3 V) |
| **24** | `P0_5` | `INT1` | LIS2DW12 Pin 12 (Interrupción de despertar por movimiento) |

### 2.3 Configuración Crítica de Componentes
* **Acelerómetro (`LIS2DW12TR`):** Pin `SA0` conectado a `GND` (dirección I2C `0x18`). Desacoplo dedicado de `100 nF` adyacente a `VDD`/`VDDIO`.
* **Cargador (`BQ25100YFPR`):** `R_ISET = 9 kΩ` (corriente de carga segura de ~15 mA para celda de 35 mAh), `R_PRE-TERM = 6 kΩ`, `R_TS = 10 kΩ` a `GND` (simulación térmica fija a 25 °C).
* **Receptor Qi (`BQ51003YFPT`):** Resistencias `FOD = 200 Ω`, `TS-CTRL = 10 kΩ`, `ILIM = 316 Ω`. Capacitores de resonancia y comunicación en encapsulado `0402` accesibles para sintonización fina.
* **Divisor de Batería:** Resistencias de `2.2 MΩ` que limitan la corriente de fuga continua a `< 1 µA`.

---

## 3. Diseño de PCB y Manufactura

* **Software CAD:** Altium Designer
* **Fabricante:** JLCPCB (6 capas, 15 × 15 mm)
* **Stackup:** `JLC06161H-3313` (Prepreg L1–L2 de `0.0994 mm`, $\varepsilon_r = 4.1$)
* **Impedancia Controlada:** `50 Ω` en capa Top (`6.7 mil` de ancho de pista para RF)
* **Acabado Superficial:** ENIG (Oro Inmerso) — obligatorio para planaridad en BGA/QFN de paso `0.4 mm`
* **Tecnología de Vías:** POFV / Via-in-Pad (`0.15 mm` drill / `0.30 mm` pad, rellenas de epoxi y cubiertas de cobre)


### Archivos de Fabricación

[📄 Descargar Esquemático (PDF)](https://santiagoruzh.github.io/MagicDie-Docs/assets/MagicDiePDF.pdf)

[📦 Descargar Gerbers + NC Drill (ZIP)](https://santiagoruzh.github.io/MagicDie-Docs/gerbers/Gerber_DadoFinal.zip)


---

## 4. Firmware y Aplicación Móvil

* **Modo de Energía:** DCDC Buck activo en SDK 6 + Hibernación profunda.
* **Arquitectura BLE:** Beacon no conectable. Al detectar movimiento (`INT1`) y estabilizarse el dado, el DA14531 calcula la cara superior (1–6), lee el porcentaje de batería por `ADC0`, transmite un paquete *Advertising* (Manufacturer Specific Data) y regresa a sueño profundo.
* **App Receptora:** Web App / PWA usando **Web Bluetooth API** (Chrome Android). Escucha los paquetes Beacon y genera retroalimentación háptica proporcional al número obtenido (N vibraciones cortas).

---

## 5. Ensamblaje Mecánico y Encapsulado

1. **Centro de Masa:** La batería LiPo `501010` se posiciona en el centro geométrico del cubo de `15 × 15 × 15 mm` para evitar sesgos de peso.
2. **Blindaje Magnético:** La bobina TDK (`0.34 mm` de espesor) incluye lámina de ferrita integrada; se orienta con la ferrita hacia el PCB/batería y el cobre hacia la cara exterior.
3. **Vaciado:** Resina epóxica transparente de alto espesor (sin pigmentos de carbón ni metálicos para evitar atenuación RF a 2.4 GHz), relación 2:1, curado lento de 48–72 horas.


## 6. Evidencias y Demostración

### 6.1 Prototipo físico

![Prototipo MagicDie](assets/PrototypeMagicDie.png)

### 6.2 Diseño electrónico — Vistas 3D

| Vista frontal | Vista posterior |
|:---:|:---:|
| **Front 3D** | **Back 3D** |
| ![Front 3D](assets/Front%203D.png) | ![Back 3D](assets/Back%203D.png) |

### 6.3 Diseño electrónico — Vistas 2D

| Vista frontal | Vista posterior |
|:---:|:---:|
| **Front 2D** | **Back 2D** |
| ![Front 2D](assets/Front%202D.png) | ![Back 2D](assets/Back%202D.png) |

### 6.4 Documentación técnica

[📄 Descargar Esquemático (PDF)](https://santiagoruzh.github.io/MagicDie-Docs/assets/MagicDiePDF.pdf)

---

## 6. Evidencias y Demostración

* *(Insertaré aquí fotos del PCB ensamblado una vez me llegue, prueba de carga Qi con multímetro y captura de la Web App)*
