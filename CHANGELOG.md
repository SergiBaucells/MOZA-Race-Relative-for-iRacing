# Changelog / Historial de cambios

## v1.1.0 — Release pending / Publicación pendiente

### English

- Renamed the project to **MOZA Race Relative for iRacing**.
- Added a single `.azomdash` installation package for AZOM 2.0 builds that support custom channels. The package includes the dashboard and 11 channel mappings; speed and gear use AZOM defaults.
- Replaced six repurposed telemetry channels with dedicated custom channels: `RaceRelativeAheadTrend`, `RaceRelativeBehindTrend`, `CarSettingsMask`, `RaceOvertakeActive`, `OvertakeTimeRemaining` and `OvertakeCooldown`.
- Replaced the three JavaScript channel mappings with NCalc formulas for relative gap trends and dynamic car settings. No JavaScript channel mappings or manual mapping setup are required on a supported build.
- Synchronized the internal dashboard name with the package manifest to address an activation issue observed during testing.
- Verified clean installation, live telemetry, changes of opponent and session, and configuration persistence after restarting SimHub and the wheel on the author's MOZA CS Pro setup, using the Ferrari 296 GT3 and Super Formula SF23.
- Updated the bilingual documentation, editable dashboard source, mapping reference and preview image.
- Retained v1.0.0 as the legacy manual installation option for older AZOM versions.

**Compatibility:** Tested with an AZOM 2.0 Alpha build supporting custom channels. KS Pro and Mustang GTD have a matching display format but have not been physically tested. DRS behaviour and independent installations on other systems remain unverified.

### Español

- Renombrado el proyecto a **MOZA Race Relative for iRacing**.
- Añadido un paquete de instalación único `.azomdash` para compilaciones de AZOM 2.0 compatibles con canales personalizados. Incluye el diseño y 11 asignaciones de canales; la velocidad y la marcha utilizan los valores predeterminados de AZOM.
- Sustituidos seis canales reutilizados por canales personalizados con nombres propios: `RaceRelativeAheadTrend`, `RaceRelativeBehindTrend`, `CarSettingsMask`, `RaceOvertakeActive`, `OvertakeTimeRemaining` y `OvertakeCooldown`.
- Sustituidas las tres asignaciones JavaScript por fórmulas NCalc para las tendencias de los relativos y los indicadores dinámicos de ajustes del coche. No se necesitan asignaciones JavaScript ni configuración manual de los mappings en una compilación compatible.
- Sincronizado el nombre interno del dashboard con el manifiesto del paquete para resolver un problema de activación observado durante las pruebas.
- Verificadas la instalación limpia, la telemetría en directo, los cambios de rival y sesión y la persistencia de la configuración tras reiniciar SimHub y el volante en el equipo del autor con MOZA CS Pro, Ferrari 296 GT3 y Super Formula SF23.
- Actualizadas la documentación bilingüe, el diseño editable, la referencia de asignaciones y la imagen de previsualización.
- Conservada la v1.0.0 como alternativa de instalación manual para versiones anteriores de AZOM.

**Compatibilidad:** Probado con una compilación Alpha de AZOM 2.0 compatible con canales personalizados. KS Pro y Mustang GTD comparten el formato de pantalla, pero no se han probado físicamente. El comportamiento del DRS y las instalaciones independientes en otros equipos siguen pendientes de validación.

## v1.0.0 — 2026-11-30
- Initial community release / Primera edición comunitaria.
- CS Pro layout and 13 channel mappings; bilingual instructions.
- Tested on the author’s Ferrari 296 GT3 and Super Formula SF23 setup.
- Personal device settings deliberately excluded.
