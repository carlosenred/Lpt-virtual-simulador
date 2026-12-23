# LPT Virtual Simulador (para Proteus 9)

![Windows](https://img.shields.io/badge/Platform-Windows%2011-blue)
![Proteus](https://img.shields.io/badge/Proteus-9%20(x64)-orange)
![Licencia](https://img.shields.io/badge/License-MIT-green)

Emulador de **puerto paralelo (LPT) en modo usuario** para Windows, listo para usar con **Proteus 9** a través del modelo VSM `portv.dll` y el componente **LPT02**.

No requiere LPT físico, ni driver de kernel, ni firma digital, ni permisos de administrador. Todo el estado del puerto se comparte entre procesos mediante la sección de memoria `Local\LptVirtual_Shm`.

```
Programa / GUI  ──►  vlpt.dll (Inp32/Out32)  ──┐
                                                ├──►  Local\LptVirtual_Shm  ◄──►  portv.dll  ──►  Proteus 9 (LPT02)
lpt_emulator.exe / vlpt_gui.exe ────────────────┘         (pines del esquemático)
```

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `Luces LPT.pdsprj` | Proyecto de ejemplo para Proteus 9: componente **LPT02** con 8 LEDs en `D0..D7`. Ya apunta a `portv.dll`. |
| `portv.dll` | Modelo VSM x64 para el componente `LPT02`. Traduce los registros emulados a los pines del esquemático (`D0..D7`, `C0..C3`, `S0..S4`). |
| `vlpt.dll` | DLL con la ABI de `InpOut32` / `InpOutx64` (`Inp32`, `Out32`, `DlPort*`, `GetPortVal`, `SetPortVal`). Los programas heredados escriben al LPT virtual sin recompilar. |
| `vlpt_gui.exe` | Panel gráfico con LEDs de `DATA`, `STATUS`, `CONTROL` y pines externos; permite conmutar bits con clic e incluye icono en la bandeja. |
| `lpt_emulator.exe` | GUI Win32 con conector DB25, bits clicables, patrón caminante, pulsos de `~STROBE`/`~ACK`, registro de actividad y puente con la memoria compartida de Proteus. |
| `imagen.png` | Captura de referencia del simulador. |

## Puesta en marcha

1. Copiá `portv.dll` junto al archivo `.pdsprj` (o a  
   `C:\ProgramData\Labcenter Electronics\Proteus 9 Professional\Models`).
2. Abrí `Luces LPT.pdsprj` en **Proteus 9 (x64)** y pulsá **Play**.
   - En `%TEMP%\vlpt_vsm.log` debe aparecer `setup: ... pines=12 (LPT02 OK)` y `shm=ok`.
3. En otra ventana, arrancá una de las GUI para manejar los pines:
   ```powershell
   .\vlpt_gui.exe
   # o
   .\lpt_emulator.exe --base 0x378
   ```
4. Hacé clic en los bits **D0…D7** de la GUI: los 8 LEDs del esquemático cambian en el siguiente ciclo de simulación.

> Si el componente `LPT02` de tu biblioteca apunta al `PORT.DLL` antiguo de 32 bits, actualizá la propiedad `MODDLL=portv.dll` en `LPT02.LIB` o usá el `.pdsprj` incluido en este repositorio, que ya usa el modelo nuevo.

## Registros emulados

Dirección base por defecto: `0x378` (`0x278` y `0x3BC` también disponibles).

| Dirección | Registro | Bits |
| --- | --- | --- |
| `base+0` | `DATA` | `D0…D7` (pines 2–9). Con `DIR=1` pasa a entrada y devuelve lo que conduce el circuito externo. |
| `base+1` | `STATUS` | `nBUSY(7)`, `nACK(6)`, `PE(5)`, `SELECT(4)`, `nERROR(3)` |
| `base+2` | `CONTROL` | `nSTROBE(0)`, `nAUTOFEED(1)`, `nINIT(2)`, `nSELECT(3)`, `IRQEN(4)`, `DIR(5)` |

Salvo `DIR`, las señales son activas en bajo (`nSTROBE=0` significa *strobe* activo). Un puerto no registrado devuelve `0xFF` (bus flotante).

### Mapa de pines en Proteus

| Pines del componente | Registro | Notas |
| --- | --- | --- |
| `D0`…`D7` | `DATA` (`base+0`) | salida; Entrada cuando `DIR=1` |
| `C0` | `nSTROBE` | invertido |
| `C1` | `nAUTOFEED` | invertido |
| `C2` | `nINIT` | activo en bajo |
| `C3` | `nSELECT` | invertido |
| `S0`…`S4` | `STATUS` | opcionales, según el símbolo |

La base se puede cambiar con la propiedad `BASE` del componente (`0x378` por defecto) o con `--base` en `lpt_emulator.exe`.

## Usarlo desde tu propio programa

Los programas que ya usan `InpOut32`/`InpOutx64` funcionan sin cambios poniendo `vlpt.dll` junto al `.exe`:

```c
typedef void (__stdcall *Out32Fn)(short, short);
typedef short (__stdcall *Inp32Fn)(short);

HMODULE dll = LoadLibraryA("vlpt.dll");
Out32Fn Out32 = (Out32Fn)GetProcAddress(dll, "Out32");
Inp32Fn Inp32 = (Inp32Fn)GetProcAddress(dll, "Inp32");

Out32(0x378, 0xAA);     // patrón alterno en D0..D7
short st = Inp32(0x379); // leer STATUS
```

En C++:

```cpp
#include "lpt.h"

LptPort lpt(0x378);
lpt.writeControl(LptPort::nINIT | LptPort::nSELECT);
lpt.writeData(0x0F);
lpt.pulse(LptPort::nSTROBE, 2);
```

## Limitaciones

- **No crea `\\.\LPT1` ni es un driver**: no intercepta `CreateFile("\\.\LPT1")`, `WriteFile` ni el spooler de impresión de Windows. Solo funciona con programas que usan `Inp32/Out32`, la GUI o el modelo `portv.dll`.
- No hay IRQ, ECP, EPP ni DMA reales; las direcciones `base+3..+7` devuelven `0xFF` y el acceso a memoria física (`MapPhysToLin`, `GetPhysLong`) devuelve error a propósito.
- El estado se comparte dentro de la **misma sesión de Windows** (`Local\`); si no queda ningún proceso con la sección abierta, se reinicia.
- No es tiempo real (hay jitter de milisegundos) ni modela electricidad, retardos o niveles analógicos.
- Pensado para **pruebas, docencia y simulación en Proteus**, no para controlar hardware real.

## Licencia

Distribuido bajo la **Licencia MIT**. Ver [LICENSE](LICENSE).

> Copyright (c) 2026 Carlos.
