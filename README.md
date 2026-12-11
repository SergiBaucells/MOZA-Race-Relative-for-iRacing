# 🏁 MOZA Race Relative for iRacing

![GitHub release](https://img.shields.io/github/v/release/SergiBaucells/MOZA-Race-Relative-for-iRacing)
![GitHub downloads](https://img.shields.io/github/downloads/SergiBaucells/MOZA-Race-Relative-for-iRacing/total)
![GitHub stars](https://img.shields.io/github/stars/SergiBaucells/MOZA-Race-Relative-for-iRacing)
![Free](https://img.shields.io/badge/Price-Free-brightgreen)

**iRacing · SimHub · AZOM 2.0 · MOZA displays**

[English](#english) | [Español](#español)

![MOZA Race Relative dashboard preview](images/dashboard-preview.webp)

## 📥 Download / Descarga

[**Download v1.1.0 / Descargar v1.1.0**](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/releases/tag/v1.1.0)

Download `MOZA_Race_Relative_v1.1.0.azomdash` for AZOM 2.0 with custom-channel support. / Descarga `MOZA_Race_Relative_v1.1.0.azomdash` para AZOM 2.0 con soporte de canales personalizados.

[Legacy v1.0.0 (manual setup) / Versión anterior v1.0.0 (configuración manual)](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/releases/tag/v1.0.0)

## English

A free, open-source community race dashboard for iRacing, designed for the integrated MOZA steering wheel display and powered by SimHub and AZOM.

### Features

- Live speed, gear, position and current lap.
- Delta, best lap and last lap times.
- Relative gaps to the cars ahead and behind, with dynamic CLOSING / OPENING indicators.
- Traction Control (TC), ABS and Brake Bias, with temporary highlights when settings change.
- TC and ABS availability indicators, and ERS information on compatible cars.
- Overtake / Push to Pass status, remaining time and cooldown.
- Race flags, pit limiter and engine temperature warning.
- DRS indicator on compatible cars (pending further validation).

### What's new in v1.1.0

- Single `.azomdash` package containing the layout and 11 channel mappings.
- Six dedicated custom channels instead of repurposing unrelated telemetry channels.
- All channel mapping formulas use NCalc rather than JavaScript. No manual mapping setup is required on a supported AZOM build.
- Clean installation and configuration persistence verified on the author's setup.

### Compatibility and requirements

- Windows and iRacing.
- [SimHub](https://www.simhubdash.com/download-2/).
- [AZOM](https://github.com/giantorth/AZOM/releases) **2.0** with support for importing custom channels. The dashboard was tested with an AZOM 2.0 Alpha build that includes this feature; not all earlier Alpha builds support it.
- [benofficial2's Official Overlays](https://github.com/fixfactory/bo2-official-overlays/releases), installed and enabled in SimHub.

| Display | Status |
| --- | --- |
| MOZA CS Pro | Tested on physical hardware |
| MOZA KS Pro | Matching display format (780 × 248); not physically tested |
| MOZA Mustang GTD | Matching display format (780 × 248); not physically tested |

### Installation

1. Back up your existing settings and install or enable the required plugins.
2. Download `MOZA_Race_Relative_v1.1.0.azomdash` from the v1.1.0 release.
3. Close MOZA Pit House completely, including its system tray process, before using AZOM.
4. In SimHub, open **Devices → MOZA CS Pro → Configuration → Dashboard** (or the corresponding supported device).
5. Click **Import dashboard/panel**, choose the `.azomdash` file and enable upload to the device.
6. Confirm the import, select **MOZA Race Relative for iRacing**, and make sure telemetry is enabled.
7. Start iRacing and verify live telemetry.

See the [installation and channel mapping guide](INSTALL_AND_MAPPINGS.md) for troubleshooting and technical reference. You should not need to configure the mappings manually.

### Tested vehicles

- Ferrari 296 GT3.
- Super Formula SF23.

The corrected v1.1.0 package was tested after a clean dashboard installation and after restarting SimHub and the wheel. Other vehicles, other physical displays, DRS behaviour and independent installations on other systems have not yet been validated.

## Español

Dashboard comunitario gratuito y de código abierto para iRacing, diseñado para la pantalla integrada de los volantes MOZA y desarrollado mediante SimHub y AZOM.

### Funcionalidades

- Velocidad, marcha, posición y vuelta actual en tiempo real.
- Delta, mejor vuelta y última vuelta.
- Distancia relativa a los coches de delante y detrás, con indicadores dinámicos CLOSING / OPENING.
- Control de tracción (TC), ABS y reparto de frenada (Brake Bias), con resaltado temporal al modificar los ajustes.
- Indicadores de disponibilidad de TC y ABS e información de ERS en coches compatibles.
- Estado del Overtake / Push to Pass, tiempo restante y tiempo de recuperación (cooldown).
- Banderas, limitador de boxes y aviso de temperatura del motor.
- Indicador DRS en vehículos compatibles (pendiente de validación adicional).

### Novedades de la v1.1.0

- Paquete único `.azomdash` con el diseño y 11 asignaciones de canales.
- Seis canales personalizados con nombres propios, sin reutilizar canales ajenos a su función.
- Todas las fórmulas de asignación utilizan NCalc en lugar de JavaScript. No es necesario configurar los mappings manualmente en una versión compatible de AZOM.
- Instalación limpia y persistencia de configuración verificadas en el equipo del autor.

### Compatibilidad y requisitos

- Windows e iRacing.
- [SimHub](https://www.simhubdash.com/download-2/).
- [AZOM](https://github.com/giantorth/AZOM/releases) **2.0** con soporte para importar canales personalizados. Se ha probado con una compilación Alpha de AZOM 2.0 que incluye esta función; no todas las Alpha anteriores la admiten.
- [benofficial2's Official Overlays](https://github.com/fixfactory/bo2-official-overlays/releases), instalado y habilitado en SimHub.

| Pantalla | Estado |
| --- | --- |
| MOZA CS Pro | Probado en el dispositivo físico |
| MOZA KS Pro | Formato de pantalla coincidente (780 × 248); sin prueba física |
| MOZA Mustang GTD | Formato de pantalla coincidente (780 × 248); sin prueba física |

### Instalación

1. Haz una copia de seguridad de tus ajustes e instala o habilita los plugins necesarios.
2. Descarga `MOZA_Race_Relative_v1.1.0.azomdash` desde la release v1.1.0.
3. Cierra completamente MOZA Pit House, también en la bandeja del sistema, antes de utilizar AZOM.
4. En SimHub, entra en **Devices → MOZA CS Pro → Configuración → Tablero** (o en el dispositivo compatible correspondiente).
5. Pulsa **Importar panel**, selecciona el archivo `.azomdash` y activa la subida al dispositivo.
6. Confirma la importación, selecciona **MOZA Race Relative for iRacing** y comprueba que la telemetría esté activada.
7. Inicia iRacing y verifica la telemetría en tiempo real.

Consulta la [guía de instalación y asignaciones](INSTALL_AND_MAPPINGS.md) para solucionar problemas y consultar la referencia técnica. No debería ser necesario configurar los mappings manualmente.

### Vehículos probados

- Ferrari 296 GT3.
- Super Formula SF23.

El paquete corregido de la v1.1.0 se ha probado tras una instalación limpia del dashboard y después de reiniciar SimHub y el volante. Otros vehículos, otras pantallas físicas, el comportamiento del DRS y las instalaciones independientes en otros equipos todavía están pendientes de validación.

## 📷 On the wheel / En el volante

![MOZA CS Pro with the race dashboard](moza-cs-pro-sf23.webp)

## 🛠️ Support / Soporte

Found a bug or have a suggestion? Include your AZOM version, wheel model and relevant screenshots when reporting an issue.

¿Has encontrado algún error o tienes alguna sugerencia? Incluye tu versión de AZOM, modelo de volante y capturas relevantes al notificar una incidencia.

[Report a bug / Notificar un error](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/issues)

## 🎮 Other projects / Otros proyectos

### iRacing Button Box for SimHub

Free touchscreen button box for iRacing with race controls, pit strategy and live telemetry.

Botonera táctil gratuita para iRacing con controles de carrera, estrategia de boxes y telemetría en tiempo real.

[View project / Ver proyecto](https://github.com/SergiBaucells/iRacing-Button-Box-SimHub)

## 📋 Changelog

[Version history / Historial de versiones](CHANGELOG.md)

## 📄 License / Licencia

The repository's original work is distributed under the [MIT License](LICENSE). The AZOM distribution package declares [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) in its manifest. Third-party dependencies are not redistributed and retain their own licenses.

El trabajo original del repositorio se distribuye bajo la [licencia MIT](LICENSE). El paquete de distribución de AZOM declara [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) en su manifiesto. Las dependencias de terceros no se redistribuyen y conservan sus respectivas licencias.

## 🤝 Credits / Créditos

Created by / Creado por **Xixa (Sergi Baucells)**.

Special thanks to / Agradecimientos a:

- SimHub developers.
- giantorth — AZOM, especially for supporting custom channels and helping test the new sharing workflow.
- benofficial2 — Official Overlays.
- The sim racing community / La comunidad de simracing.

Independent community project. Not affiliated with MOZA Racing or iRacing.

Proyecto comunitario independiente, no afiliado a MOZA Racing ni a iRacing.

---

**Enjoy the race! / ¡Nos vemos en pista! 🏁**
