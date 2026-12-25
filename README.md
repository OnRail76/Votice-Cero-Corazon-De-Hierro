# VÓRTICE CERO: CORAZÓN DE HIERRO

**V1.0 · Tony C. Ware · Atari XL/XE · 2026**

<p align="center"><img src="Vortice_Cero_Caratula.png" width="360" alt="Vórtice Cero: Corazón de Hierro — carátula original"></p>

Shoot 'em up vertical para ordenadores Atari de 8 bits, con cinco fases, cinco jefes, tres niveles de arma, EMP y escudo. Motor en ensamblador 6502 y generadores de recursos en Python.

## Descargas

- [Juego V1.0 (XEX)](https://github.com/OnRail76/Votice-Cero-Corazon-De-Hierro/raw/refs/heads/main/VorticeCero.xex) — ejecutable de 34.535 bytes.
- [Releases: paquete completo y documentación](https://github.com/OnRail76/Votice-Cero-Corazon-De-Hierro/releases).

El paquete completo reúne código fuente, capturas, atlas gráfico, instrucciones, memoria de desarrollo, documento de diseño, vídeo y Banco Atari8 con su manual.

## Cómo jugar

- Atari XL/XE con 64 KB de RAM; PAL recomendado. No compatible con Atari 400/800.
- Abre `VorticeCero.xex` en Altirra o Atari800. También puede cargarse en un Atari real mediante un dispositivo compatible con XEX.
- Joystick en puerto 1: mover y disparar. Espacio: EMP. OPTION: pausa.

El proyecto se ha probado en Atari800 según la memoria de desarrollo; la comprobación en hardware real queda pendiente.

## Reconstrucción en Linux

Dentro del ZIP completo:

```bash
bash Banco_Atari8/herramientas/prepara.sh
python3 Fuentes/build.py
```

El ejecutable se genera en `Fuentes/build/VorticeCero.xex`. El banco de trabajo contiene las herramientas y documentación del entorno Atari8.

**© 2026 Tony C. Ware.**
