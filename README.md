# Hekatan CAE · 15 ejemplos

[![Ver los ejemplos](https://img.shields.io/badge/%E2%96%B6%20ejemplos-en%20vivo-2ea44f)](https://giorgioburbanelli89.github.io/hekatan-cae-demos/)

**Barras, contacto, soldadura, pernos, conexiones de acero y piezas de hormigón calculadas con Hekatan CAE: gíralas en 3D, aplica la carga paso a paso y lee el esfuerzo con el cursor.**

### ▶ Pruébalo ya · Try it now
**https://giorgioburbanelli89.github.io/hekatan-cae-demos/** — funciona en PC y celular.

![Placa base de columna CFT con pernos de corte: von Mises y curva momento-giro](docs/img/placa_base_cft.png)

---

## Español

### Qué ves
- **Modelo 3D** con la malla y el esfuerzo de **von Mises** en colores; pasa el cursor (o toca) para leer el valor.
- **▶ Ver la carga**: la pieza se carga paso a paso; o mueve el deslizador *Paso de carga*.
- **Curva** del ejemplo (p. ej. momento contra desplazamiento) con el paso actual marcado.
- **Deformada** ampliada con su propio deslizador.

### Los 15 ejemplos (enlace directo `?e=`)
| Ejemplo | Enlace |
|---|---|
| **Serie *Abaqus vs Hekatan CAE*** | |
| 1 · Barra a tracción, elástica | [?e=s1](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s1) |
| 2 · Barra a tracción, el acero fluye (plasticidad) | [?e=s2](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s2) |
| 3 · Dos placas en contacto (tensión plana) | [?e=s3](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s3) |
| 3b · El contacto deforma la placa A (resortes en serie) | [?e=s3b](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s3b) |
| 6 · Placa soldada en media junta | [?e=s6](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s6) |
| 6b · El cordón de soldadura como pieza | [?e=s6b](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s6b) |
| 7 · Placas solapadas con 2 pernos | [?e=s7](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s7) |
| 7b · Pernos en agujeros (contacto perno-agujero) | [?e=s7b](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=s7b) |
| Barra corroída a carga cíclica, con pandeo | [?e=barcorr](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=barcorr) |
| **Conexiones y elementos** | |
| Placa base, sección I | [?e=i](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=i) |
| Placa base, tubo hueco HSS | [?e=hss](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=hss) |
| Placa base, tubo relleno CFT | [?e=cft](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=cft) |
| Columna CFT con pernos de corte | [?e=cftcol](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=cftcol) |
| Viga de hormigón armado con barras y estribos | [?e=viga](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=viga) |
| Conexión RBS (viga de sección reducida a columna cajón) | [?e=rbs](https://giorgioburbanelli89.github.io/hekatan-cae-demos/?e=rbs) |

### De dónde salen los resultados
- Son resultados **ya calculados** con Hekatan CAE; esta página los muestra y **no recalcula**.
- Cada ejemplo se comparó con Hekatan CAE paso a paso (valores, escala de colores y curva): ver [VERIFICACION.md](VERIFICACION.md).
- La viga de hormigón reproduce la geometría de la viga **A1 de Vecchio y Shim (2004)**, *J. Struct. Eng.* 130(3).
- La comparación con Abaqus se muestra en la serie de videos *Abaqus vs Hekatan CAE* ([YouTube](https://www.youtube.com/@hekatanengineers)).

---

## English

**Bars, contact, welds, bolts, steel connections and concrete members computed with Hekatan CAE: rotate them in 3D, apply the load step by step and read the stress under the cursor.**

**▶ Try it now:** https://giorgioburbanelli89.github.io/hekatan-cae-demos/ (PC and phone)

- 3D mesh with von Mises colours and hover readout; step-by-step loading; load-response curve; scalable deformed shape.
- 15 examples, each with a direct link `?e=s1 | s2 | s3 | s3b | s6 | s6b | s7 | s7b | barcorr | i | hss | cft | cftcol | viga | rbs` (table above).
- Precomputed results only: this page does not recalculate. Comparison with Hekatan CAE: [VERIFICACION.md](VERIFICACION.md). The concrete beam follows beam A1 of Vecchio & Shim (2004).
- Interface in Spanish.

---

## Familia Hekatan · Hekatan family
| Programa | Para qué · What for | Abrir |
|---|---|---|
| **Hekatan Struct** | Estructuras FEM · structural FEM | [web](https://giorgioburbanelli89.github.io/hekatan-struct-lineal/workspace/) |
| **Hekatan Geotechnic** | Taludes y muros (GeoFEM) · slopes & walls | [web](https://giorgioburbanelli89.github.io/hekatan-geotechnic/) |
| **Hekatan CAE (demos)** | Conexiones y piezas, resultados ya calculados · connections, precomputed results | [web](https://giorgioburbanelli89.github.io/hekatan-cae-demos/) |
| **Hekatan LISP** | Hojas de cálculo simbólicas · symbolic worksheets | [web](https://giorgioburbanelli89.github.io/hekatan-lisp/) |
| **Hekatan Math Studio** | Ecuaciones por nodos, simbólico, CAD · node-based equations | [web](https://giorgioburbanelli89.github.io/hekatan-mathstudio-web/) |
| **Hekatan Lab** | MATLAB `.m` → reporte · MATLAB `.m` → report | [web](https://giorgioburbanelli89.github.io/hekatan-lab/) · [Windows](https://github.com/GiorgioBurbanelli89/hekatan-lab/releases/latest) |
| **Hekatan Code** | Una hoja en 20+ lenguajes · one sheet, 20+ languages | [web](https://giorgioburbanelli89.github.io/hekatan-code/) |
| **Hekatan Modelos** | Formatos de archivo para escribir modelos (también con IA) · file formats | [repo](https://github.com/GiorgioBurbanelli89/hekatan-modelos) |

## Canales · Channels
[YouTube @hekatanengineers](https://www.youtube.com/@hekatanengineers) ·
[Instagram @hekatancae](https://www.instagram.com/hekatancae/) ·
[Telegram Hekatan Engineers](https://t.me/+q4ncaHE85t43Yjgx) ·
[LinkedIn — Jorge Burbano](https://www.linkedin.com/in/jorge-burbano-037444113/) ·
[TikTok @hekatan.engineers](https://www.tiktok.com/@hekatan.engineers)

## Derechos · Rights
© Hekatan Engineers. Todos los derechos reservados. Usa three.js y Tweakpane (licencia MIT).

