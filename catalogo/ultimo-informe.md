# Informe de actualización del catálogo (2026-12-31 04:06)

⚠️ 4 módulo(s) requieren atención · 52 sin cambios.

## Actualizado (1)

- **ultrahand**: 2.7.0 -> 2.7.1 (estructura validada, firma SHA256 generada)

<details><summary>Estructura en la microSD</summary>

Cambios respecto a la versión anterior:
```diff
(misma estructura de archivos)
```
Contenido final en la microSD:
```
/atmosphere/contents/420000000007E51A/exefs.nsp
/atmosphere/contents/420000000007E51A/flags/boot2.flag
/atmosphere/contents/420000000007E51A/toolbox.json
/atmosphere/contents/420000000007E51B/exefs.nsp
/atmosphere/exefs_patches/audio_mastervolume/3a75b4a62dad189b2c8b30e4dedb4e15ece56850.ips
/atmosphere/exefs_patches/audio_mastervolume/62b74bae7163b0ea9b29ed5a050c09cd8299c14e.ips
/atmosphere/exefs_patches/audio_mastervolume/d1e98d469d5bd0e878fdb06e7ca517ba411d4682.ips
/atmosphere/exefs_patches/audio_mastervolume/e163d0b718e32f87430ca8c98fda2e22ba733990.ips
/config/ultrahand/.sounds/default.zip
/config/ultrahand/assets/ppkantorski-1.rgba
/config/ultrahand/assets/ppkantorski-2.rgba
/config/ultrahand/flags/NTP_SYNC_PENDING.flag
/config/ultrahand/lang/de.json
/config/ultrahand/lang/en.json
/config/ultrahand/lang/es.json
/config/ultrahand/lang/fr.json
/config/ultrahand/lang/it.json
/config/ultrahand/lang/ja.json
/config/ultrahand/lang/ko.json
/config/ultrahand/lang/nl.json
/config/ultrahand/lang/pl.json
/config/ultrahand/lang/pt.json
/config/ultrahand/lang/ru.json
/config/ultrahand/lang/uk.json
/config/ultrahand/lang/zh-cn.json
/config/ultrahand/lang/zh-tw.json
/config/ultrahand/payloads/ultrahand_updater.bin
/config/ultrahand/sounds/enter.wav
/config/ultrahand/sounds/exit.wav
/config/ultrahand/sounds/hold.wav
/config/ultrahand/sounds/main_settings.wav
/config/ultrahand/sounds/move.wav
/config/ultrahand/sounds/notification.wav
/config/ultrahand/sounds/off.wav
/config/ultrahand/sounds/on.wav
/config/ultrahand/sounds/settings.wav
/config/ultrahand/sounds/tick.wav
/config/ultrahand/sounds/wall.wav
/config/ultrahand/themes/classic.ini
/config/ultrahand/themes/ultra.ini
/config/ultrahand/wallpapers/atmosphere.rgba
/switch/.overlays/ovlmenu.ovl
/switch/Ultrahand-Reload/Ultrahand-Reload.nro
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

