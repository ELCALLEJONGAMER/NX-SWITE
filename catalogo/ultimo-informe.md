# Informe de actualización del catálogo (2026-12-24 16:05)

⚠️ 4 módulo(s) requieren atención · 52 sin cambios.

## Actualizado (1)

- **sphaira**: 1.1.5 -> 1.1.6 (estructura validada, firma SHA256 generada)

<details><summary>Estructura en la microSD</summary>

Cambios respecto a la versión anterior:
```diff
(misma estructura de archivos)
```
Contenido final en la microSD:
```
/config/sphaira/plugins/video.plugin
/nx2/switch/sphaira/sphaira.nro
/switch/sphaira/sphaira.nro
```

</details>


## Manual (3)

- **mgba**: 0.10.5 -> 0.11.0: MOVERARCHIVO espera 'switch/mGBA-0.11.0-switch/mgba.nro' pero no está en el paquete nuevo

<details><summary>Estructura en la microSD</summary>

Cambios respecto a la versión anterior:
```diff
+ /switch/mGBA-0.11.0-switch/CHANGES
+ /switch/mGBA-0.11.0-switch/LICENSE
+ /switch/mGBA-0.11.0-switch/licenses/inih.txt
+ /switch/mGBA-0.11.0-switch/README.md
+ /switch/mGBA-0.11.0-switch/README_DE.md
+ /switch/mGBA-0.11.0-switch/README_ES.md
+ /switch/mGBA-0.11.0-switch/README_JP.md
+ /switch/mGBA-0.11.0-switch/README_ZH_CN.md
```
Contenido final en la microSD:
```
/switch/mGBA-0.11.0-switch/CHANGES
/switch/mGBA-0.11.0-switch/LICENSE
/switch/mGBA-0.11.0-switch/licenses/inih.txt
/switch/mGBA-0.11.0-switch/README.md
/switch/mGBA-0.11.0-switch/README_DE.md
/switch/mGBA-0.11.0-switch/README_ES.md
/switch/mGBA-0.11.0-switch/README_JP.md
/switch/mGBA-0.11.0-switch/README_ZH_CN.md
/switch/mgba/mgba.nro
```

</details>

- **themezernx**: GitHubRepo (suchmememanyskill/themezer-nx) no coincide con las URLs (ThemezerNX/Themezer-NX)
- **sysclk**: 2.0.1 -> 2.0.2: el asset 'sys-clk-2.0.1-21fix.zip' tiene 0 equivalentes en la nueva release

