# Hekatan CAE · 15 ejemplos

Visor de resultados ya calculados: https://giorgioburbanelli89.github.io/hekatan-cae-demos/

Es la interfaz de Hekatan CAE (visor, campos, cortes, partes, pasos, curva y secuencia de falla) con los resultados de cada paso
ya calculados. **No incluye el motor de cálculo**: no recalcula.

Ejemplos, de lo más básico a lo más avanzado:

- Serie «Abaqus vs Hekatan CAE»: 1 barra elástica (`?e=s1`), 2 barra que fluye (`s2`), 3 placas que se tocan (`s3`),
  3b el contacto deforma A (`s3b`), 6 placa soldada (`s6`), 6b cordón de soldadura (`s6b`), 7 placa empernada (`s7`),
  7b pernos en agujeros (`s7b`) y barra corroída cíclica (`barcorr`).
- Conexiones y elementos: sección I (`i`), tubo hueco HSS (`hss`), tubo relleno CFT (`cft`), pernos de corte CFT (`cftcol`),
  viga de hormigón (`viga`) y conexión RBS (`rbs`).

La comparación de los valores de esta página con Hekatan CAE está en [VERIFICACION.md](VERIFICACION.md).

© Hekatan Engineers. Todos los derechos reservados. Usa three.js y Tweakpane (licencia MIT).

La viga de hormigón reproduce la geometría de la viga A1 de Vecchio y Shim (2004), J. Struct. Eng. 130(3).
