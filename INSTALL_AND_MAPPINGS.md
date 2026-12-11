# Installation and channel mappings / Instalación y asignaciones

**MOZA Race Relative for iRacing — v1.1.0**

[English](#english) | [Español](#español) | [Channel reference / Referencia de canales](#channel-reference--referencia-de-canales)

## English

### Requirements

- Windows and iRacing.
- [SimHub](https://www.simhubdash.com/download-2/).
- [AZOM 2.0](https://github.com/giantorth/AZOM/releases), using a build that supports importing custom channels. The author's tests used a compatible 2.0 Alpha build; earlier Alpha builds may reject custom channels.
- [benofficial2's Official Overlays](https://github.com/fixfactory/bo2-official-overlays/releases), installed and enabled in SimHub. Required for relative gaps, car capabilities and Push to Pass timer data.
- MOZA CS Pro (tested). KS Pro and Mustang GTD have a matching display format but have not been physically tested by the author.

### Install v1.1.0

1. Back up your existing SimHub and AZOM settings. Install or enable the required plugins and restart SimHub.
2. Download `MOZA_Race_Relative_v1.1.0.azomdash` from the [v1.1.0 release](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/releases/tag/v1.1.0). Do not extract the package.
3. Close MOZA Pit House completely, including its system tray process, before using AZOM for dashboard telemetry.
4. Open **SimHub → Devices → MOZA CS Pro → Configuration → Dashboard** (or the equivalent supported device).
5. Click **Import dashboard/panel**, select the `.azomdash` package and verify that the import dialog lists 11 mappings, including the six custom channels below. Leave **Upload to device after import** enabled and confirm.
6. Select **MOZA Race Relative for iRacing** and enable telemetry. In the **Files** tab, refresh the wheel dashboard list if necessary and verify that the dashboard is enabled.
7. Verify that the six custom channels have assignments in the dashboard's channel mapping list. The package supplies these mappings automatically; no manual setup is required on a compatible build. Speed and gear use AZOM's default mappings.
8. Start iRacing and verify live telemetry. No firmware changes or FFB resets are needed for this installation.

### Validation and troubleshooting

- Verify speed and gear while moving, position and lap counts, delta and lap times. Complete valid timed laps and use a session with nearby opponents to test the relative indicators.
- With the Ferrari 296 GT3, check TC, ABS and Brake Bias, including the temporary highlights when settings change. With the Super Formula SF23, check TC/ABS availability, Brake Bias and Overtake status, timer and cooldown.
- If custom channels are rejected during import, check your AZOM build supports them. Update to a compatible build before retrying.
- If relatives or car settings are missing, confirm the required benofficial2 plugin is enabled and provides live properties. Check the selected dashboard and the per-dashboard mappings; do not overwrite global channel defaults.
- If uploading reaches 100% but the dashboard remains in `enabling...` or mappings are blank, confirm you are using the corrected official package. Restart SimHub and the wheel with Pit House closed. An upload reaching 100% does not alone establish that the dashboard is active. If the problem persists, report it with the AZOM build, device model and screenshots; do not reset the device or unrelated settings.
- The corrected package was tested after a clean dashboard installation and after restarting SimHub and the wheel on the author's own setup. Independent installations and other physical displays remain unverified. DRS and other condition-dependent warnings have not been exhaustively tested.

### Older AZOM versions

The [v1.0.0 release](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/releases/tag/v1.0.0) retains the legacy manual installation workflow. Its mappings are not interchangeable with v1.1.0.

## Español

### Requisitos

- Windows e iRacing.
- [SimHub](https://www.simhubdash.com/download-2/).
- [AZOM 2.0](https://github.com/giantorth/AZOM/releases), en una compilación que permita importar canales personalizados. Las pruebas del autor se realizaron con una Alpha 2.0 compatible; las Alpha anteriores pueden rechazarlos.
- [benofficial2's Official Overlays](https://github.com/fixfactory/bo2-official-overlays/releases), instalado y habilitado en SimHub. Necesario para los relativos, las capacidades del coche y los temporizadores de Push to Pass.
- MOZA CS Pro (probado). KS Pro y Mustang GTD comparten el formato de pantalla, pero el autor no los ha probado físicamente.

### Instalar la v1.1.0

1. Haz una copia de seguridad de tus ajustes de SimHub y AZOM. Instala o habilita los plugins necesarios y reinicia SimHub.
2. Descarga `MOZA_Race_Relative_v1.1.0.azomdash` desde la [release v1.1.0](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/releases/tag/v1.1.0). No descomprimas el paquete.
3. Cierra completamente MOZA Pit House, también en la bandeja del sistema, antes de utilizar AZOM para la telemetría del tablero.
4. Entra en **SimHub → Devices → MOZA CS Pro → Configuración → Tablero** (o el dispositivo compatible correspondiente).
5. Pulsa **Importar panel**, selecciona el paquete `.azomdash` y comprueba que la ventana de importación muestra 11 asignaciones, incluidos los seis canales personalizados de abajo. Deja marcada la opción **Subir al dispositivo después de importar** y confirma.
6. Selecciona **MOZA Race Relative for iRacing** y activa la telemetría. En **Archivos**, actualiza la lista de tableros del volante si es necesario y comprueba que el dashboard está habilitado.
7. Verifica que los seis canales personalizados tienen asignaciones en la lista de canales del tablero. El paquete incluye estas asignaciones automáticamente; no es necesario configurarlas manualmente en una compilación compatible. La velocidad y la marcha utilizan las asignaciones predeterminadas de AZOM.
8. Inicia iRacing y comprueba la telemetría en tiempo real. No es necesario cambiar el firmware ni restablecer el FFB.

### Validación y solución de problemas

- Comprueba velocidad y marcha en movimiento, posición, vueltas, delta y tiempos. Completa vueltas válidas cronometradas y utiliza una sesión con rivales cercanos para verificar los relativos.
- Con el Ferrari 296 GT3, comprueba TC, ABS y Brake Bias, incluido el resaltado temporal al modificar los ajustes. Con el Super Formula SF23, verifica la disponibilidad de TC/ABS, Brake Bias y el estado, temporizador y cooldown del Overtake.
- Si los canales personalizados se rechazan durante la importación, comprueba que tu compilación de AZOM los admite. Actualiza a una compilación compatible antes de volver a intentarlo.
- Si faltan los relativos o los ajustes del coche, comprueba que el plugin de benofficial2 está habilitado y proporciona propiedades en tiempo real. Revisa el tablero seleccionado y sus asignaciones específicas; no sobrescribas los valores globales.
- Si la subida llega al 100 % pero el dashboard se queda en `enabling...` o las asignaciones están vacías, comprueba que utilizas el paquete oficial corregido. Reinicia SimHub y el volante con Pit House cerrado. Una carga al 100 % no garantiza por sí sola la activación del tablero. Si persiste el problema, notifícalo indicando la compilación de AZOM, modelo de dispositivo y capturas; no restablezcas el dispositivo ni otros ajustes.
- El paquete corregido se ha probado tras una instalación limpia del dashboard y después de reiniciar SimHub y el volante en el equipo del autor. Las instalaciones independientes y otras pantallas físicas siguen pendientes de validación. El DRS y otros avisos dependientes de condiciones específicas no se han probado exhaustivamente.

### Versiones anteriores de AZOM

La [release v1.0.0](https://github.com/SergiBaucells/MOZA-Race-Relative-for-iRacing/releases/tag/v1.0.0) conserva el procedimiento antiguo de instalación manual. Sus asignaciones no son intercambiables con las de la v1.1.0.

## Channel reference / Referencia de canales

[ChannelMappings.json](ChannelMappings.json) contains the exact 11 exported mappings, with the `v1/gameData/` prefix. It is a technical reference, **not an importable device profile**. Do not replace your AZOM settings with it. Install using the `.azomdash` file instead. All computed channel mappings use NCalc; the dashboard's internal rendering expressions are separate from these mappings.

[ChannelMappings.json](ChannelMappings.json) contiene las 11 asignaciones exportadas exactas, con el prefijo `v1/gameData/`. Es una referencia técnica, **no un perfil importable del dispositivo**. No sustituyas los ajustes de AZOM con este archivo. Instala mediante el `.azomdash`. Todas las fórmulas de asignación utilizan NCalc; las expresiones internas de representación del tablero son independientes.

| Channel ID (suffix) | Type / Tipo | Purpose / Función |
| --- | --- | --- |
| `CarSettingsMask` | NCalc · Custom | Car capabilities and temporary setting highlights / Capacidades del coche y resaltado temporal |
| `OvertakeCooldown` | NCalc · Custom | Push to Pass cooldown / Tiempo de recuperación |
| `OvertakeTimeRemaining` | NCalc · Custom | Push to Pass time remaining / Tiempo restante |
| `RaceOvertakeActive` | Property · Custom | Push to Pass status / Estado del Overtake |
| `RaceRelativeAheadTrend` | NCalc · Custom | Ahead gap trend / Tendencia del relativo delantero |
| `RaceRelativeBehindTrend` | NCalc · Custom | Behind gap trend / Tendencia del relativo trasero |
| `DrsState` | NCalc | DRS status / Estado del DRS (shown as Drs in AZOM) |
| `RedFlag` | Property | Red flag / Bandera roja |
| `TimeGapCarAhead` | NCalc | Ahead gap / Relativo delantero |
| `TimeGapCarBehind` | NCalc | Behind gap / Relativo trasero |
| `WaterTempWarning` | NCalc | Engine temperature warning / Aviso de temperatura (shown as WaterTemperatureWarning in AZOM) |

### Encoding / Codificación

- Relative trends / Tendencias de relativos: `0` neutral, `1` CLOSING, `2` OPENING. The formulas use a 1,200 ms minimum/maximum window and a 0.08 s threshold / Las fórmulas usan una ventana de mínimos y máximos de 1.200 ms y un umbral de 0,08 s. This differs from the original JavaScript sampling and reset logic / No es una reproducción exacta del muestreo y reinicio del JavaScript original.
- `CarSettingsMask`: bit values / valores de bits `1` TC, `2` ABS, `4` ERS, `16` TC changed / modificado, `32` ABS changed / modificado, `64` Brake Bias changed / modificado, `128` valid mask / máscara activa. The change highlights use `changed(2500, ...)` / Los resaltados utilizan `changed(2500, ...)`.
- `SpeedKmh`, `Gear`, `BestLapTime` and `LastLapTime` use AZOM defaults / utilizan valores predeterminados de AZOM.

See also / Consulta también: [AZOM formula mapping documentation](https://github.com/giantorth/AZOM/blob/main/docs/ncalc-channel-mapping.md).
