# Verificación de los demos de Hekatan CAE

Generado por `src/verifica.mjs` el 2026-12-07: cada ejemplo se abrió en una sesión NUEVA de Hekatan CAE (motor C++ compilado a WASM, servidor local) y, al lado, la página pública con el mismo visor y los datos de `datos/<clave>.bin`; se compararon, paso a paso, los valores del resumen, la escala de colores del campo y la curva.

- **WASM (app)**: valor que muestra Hekatan CAE ahora. **Demo**: valor guardado en `datos/`. **Dif.**: |app − demo|.
- **Nativo MKL**: comprobado en el escritorio (HekatanCAE.exe, preferencia «nativo»): las pestañas Barra, Placas 2D y Barra corroída corren SIEMPRE en el motor WASM, también allí (estado: «Motor C++ (WASM)») → «solo WASM». Además, el motor nativo de ese escritorio se identifica como «C++ nativo (sin MKL: Eigen)». Las conexiones (placas base, columna CFT, viga, RBS) son resultados ya calculados que la app carga de archivos y no recalcula → «—».

## Resumen por ejemplo (todos los pasos guardados)

| ejemplo | pasos guardados | puntos de la curva | dif. máx. valores | dif. máx. escala de colores (relativa) | dif. máx. curva | campo distinto | errores de consola |
|---|---|---|---|---|---|---|---|
| s1 | 2 | 2 | 0 | 0 | 0 | 0 | 0 |
| s2 | 21 | 21 | 0 | 0 | 0 | 0 | 0 |
| s3 | 28 | 28 | 0 | 0 | 0 | 0 | 0 |
| s3b | 11 | 11 | 0 | 0 | 0 | 0 | 0 |
| s6 | 11 | 11 | 0 | 0 | 0 | 0 | 0 |
| s6b | 11 | 11 | 0 | 0 | 0 | 0 | 0 |
| s7 | 11 | 11 | 0 | 0 | 0 | 0 | 0 |
| s7b | 11 | 16 | 0 | 0 | 0 | 0 | 0 |
| barcorr | 60 de 161 | 1601 | 0 | 0 | 0 | 0 | 0 |
| i | 23 | 23 | 0 | 0 | 0 | 0 | 0 |
| hss | 21 | 21 | 0 | 0 | 0 | 0 | 0 |
| cft | 22 | 22 | 0 | 0 | 0 | 0 | 0 |
| cftcol | 36 | 166 | 0 | 0 | 0 | 0 | 0 |
| viga | 24 | 80 | 0 | 0 | 0 | 0 | 0 |
| rbs | 28 | 879 | 0 | 0 | 0 | 0 | 0 |

## Valores (último paso, pico de la curva)

| ejemplo | magnitud | WASM (app) | demo | dif. | nativo MKL | origen |
|---|---|---|---|---|---|---|
| s1 | F (kN) (último paso) | 10 | 10 | 0 | solo WASM | calculado ahora (WASM) |
| s1 | δ (mm) (último paso) | 0.5 | 0.5 | 0 | solo WASM | calculado ahora (WASM) |
| s1 | σ (MPa) (último paso) | 100 | 100 | 0 | solo WASM | calculado ahora (WASM) |
| s1 | máx. de la escala de colores (desplazamiento u (mm)) | 0.5 | 0.5 | 0 | solo WASM | calculado ahora (WASM) |
| s1 | curva: pico (|y| máx.) | 10 | 10 | 0 | solo WASM | calculado ahora (WASM) |
| s1 | curva: último x | 0.5 | 0.5 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | F (kN) (último paso) | 25 | 25 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | δ (mm) (último paso) | 3 | 3 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | σ (MPa) (último paso) | 250 | 250 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | εp (último paso) | 0.00175 | 0.00175 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | máx. de la escala de colores (desplazamiento u (mm)) | 3 | 3 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | curva: pico (|y| máx.) | 25 | 25 | 0 | solo WASM | calculado ahora (WASM) |
| s2 | curva: último x | 3 | 3 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | F contacto (kN) (último paso) | 0 | 0 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | B avanzó (mm) (último paso) | 3 | 3 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | Presión (MPa) (último paso) | 0 | 0 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | Hueco (mm) (último paso) | 2 | 2 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | máx. de la escala de colores (pieza) | 1 | 1 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | curva: pico (|y| máx.) | 25 | 25 | 0 | solo WASM | calculado ahora (WASM) |
| s3 | curva: último x | 3 | 3 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | F (kN) (último paso) | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | u1 cara (mm) (último paso) | -0.1428571 | -0.1428571 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | σ11 (MPa) (último paso) | -100 | -100 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | Presión (MPa) (último paso) | 100 | 100 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | máx. de la escala de colores (pieza) | 1 | 1 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | curva: pico (|y| máx.) | 0.1428571 | 0.1428571 | 0 | solo WASM | calculado ahora (WASM) |
| s3b | curva: último x | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | F (kN) (último paso) | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | u1 borde B (mm) (último paso) | 0.1189139 | 0.1189139 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | σ11 máx (MPa) (último paso) | 188.0445 | 188.0445 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | σ cordón (MPa) (último paso) | 200 | 200 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | máx. de la escala de colores (pieza) | 1 | 1 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | curva: pico (|y| máx.) | 0.1189139 | 0.1189139 | 0 | solo WASM | calculado ahora (WASM) |
| s6 | curva: último x | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | F (kN) (último paso) | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | u1 borde B (mm) (último paso) | 0.1254493 | 0.1254493 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | σ11 máx (MPa) (último paso) | 385.6282 | 385.6282 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | σ cordón (MPa) (último paso) | 200 | 200 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | máx. de la escala de colores (pieza) | 2 | 2 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | curva: pico (|y| máx.) | 0.1254493 | 0.1254493 | 0 | solo WASM | calculado ahora (WASM) |
| s6b | curva: último x | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | F (kN) (último paso) | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | Perno 1 (kN) (último paso) | 25.00004 | 25.00004 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | Perno 2 (kN) (último paso) | 24.99996 | 24.99996 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | σ11 máx (MPa) (último paso) | 148.4557 | 148.4557 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | máx. de la escala de colores (pieza) | 1 | 1 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | curva: pico (|y| máx.) | 25.00004 | 25.00004 | 0 | solo WASM | calculado ahora (WASM) |
| s7 | curva: último x | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | F (kN) (último paso) | 50 | 50 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | Presión máx (MPa) (último paso) | 90.2954 | 90.2954 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | σ11 máx (MPa) (último paso) | 497.8398 | 497.8398 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | Pares cerrados (último paso) | 34 de 64 | 34 de 64 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | máx. de la escala de colores (pieza) | 2 | 2 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | curva: pico (|y| máx.) | 87.27816 | 87.27816 | 0 | solo WASM | calculado ahora (WASM) |
| s7b | curva: último x | 180 | 180 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | σ (MPa) (último paso) | 157.9864 | 157.9864 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | Flecha (mm) (último paso) | 14.32702 | 14.32702 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | σ máx ensayo (MPa) (último paso) | 425.0113 | 425.0113 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | σ mín ensayo (MPa) (último paso) | -316.1196 | -316.1196 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | máx. de la escala de colores (εp acumulada (fibra más exigida)) | 1.083434 | 1.083434 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | curva: pico (|y| máx.) | 425.0113 | 425.0113 | 0 | solo WASM | calculado ahora (WASM) |
| barcorr | curva: último x | 0 | 0 | 0 | solo WASM | calculado ahora (WASM) |
| i | λ (último paso) | 2.1 | 2.1 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| i | δ tapa (mm) (último paso) | 23.83994 | 23.83994 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| i | V (kN) (último paso) | 84 | 84 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| i | εp máx placa (%) (último paso) | 2.17101 | 2.17101 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| i | máx. de la escala de colores (σ von Mises (MPa)) | 292.7756 | 292.7756 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| i | curva: pico (|y| máx.) | 2.1 | 2.1 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| i | curva: último x | 23.83994 | 23.83994 | 0 | — | referencia precalculada: oraculo/ de la app: placa base I ya calculada (motor WASM) |
| hss | λ (último paso) | 1.975 | 1.975 | 0 | — | referencia precalculada: ídem, HSS |
| hss | δ tapa (mm) (último paso) | 13.81474 | 13.81474 | 0 | — | referencia precalculada: ídem, HSS |
| hss | V (kN) (último paso) | 79 | 79 | 0 | — | referencia precalculada: ídem, HSS |
| hss | εp máx placa (%) (último paso) | 0.70253 | 0.70253 | 0 | — | referencia precalculada: ídem, HSS |
| hss | máx. de la escala de colores (σ von Mises (MPa)) | 259.766 | 259.766 | 0 | — | referencia precalculada: ídem, HSS |
| hss | curva: pico (|y| máx.) | 1.975 | 1.975 | 0 | — | referencia precalculada: ídem, HSS |
| hss | curva: último x | 13.81474 | 13.81474 | 0 | — | referencia precalculada: ídem, HSS |
| cft | λ (último paso) | 2.2 | 2.2 | 0 | — | referencia precalculada: ídem, CFT |
| cft | δ tapa (mm) (último paso) | 27.02579 | 27.02579 | 0 | — | referencia precalculada: ídem, CFT |
| cft | V (kN) (último paso) | 88 | 88 | 0 | — | referencia precalculada: ídem, CFT |
| cft | εp máx placa (%) (último paso) | 1.81013 | 1.81013 | 0 | — | referencia precalculada: ídem, CFT |
| cft | máx. de la escala de colores (σ von Mises (MPa)) | 275.0646 | 275.0646 | 0 | — | referencia precalculada: ídem, CFT |
| cft | curva: pico (|y| máx.) | 2.2 | 2.2 | 0 | — | referencia precalculada: ídem, CFT |
| cft | curva: último x | 27.02579 | 27.02579 | 0 | — | referencia precalculada: ídem, CFT |
| cftcol | P (kN) (último paso) | 262.1053 | 262.1053 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| cftcol | Empuje (mm) (último paso) | 6.718659 | 6.718659 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| cftcol | Q por perno (kN) (último paso) | 32.76316 | 32.76316 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| cftcol | Mises perno (MPa) (último paso) | 490 | 490 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| cftcol | máx. de la escala de colores (σ Mises acero (MPa)) | 518 | 518 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| cftcol | curva: pico (|y| máx.) | 545.7951 | 545.7951 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| cftcol | curva: último x | 6.578082 | 6.578082 | 0 | — | referencia precalculada: referencia de la app (columna CFT) |
| viga | P (kN) (último paso) | 491.2987 | 491.2987 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| viga | Flecha (mm) (último paso) | 28.08005 | 28.08005 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| viga | P máx (kN) (último paso) | 499.8161 | 499.8161 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| viga | σ barras (MPa) (último paso) | 604.1197 | 604.1197 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| viga | máx. de la escala de colores (dt (daño a tracción)) | 1 | 1 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| viga | curva: pico (|y| máx.) | 499.8161 | 499.8161 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| viga | curva: último x | 28.45576 | 28.45576 | 0 | — | referencia precalculada: referencia de la app (viga A1) |
| rbs | M (kN·m) (último paso) | -343.3 | -343.3 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
| rbs | δ punta (mm) (último paso) | -168 | -168 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
| rbs | Mises máx (MPa) (último paso) | 430 | 430 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
| rbs | PEEQ máx (último paso) | 3.187 | 3.187 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
| rbs | máx. de la escala de colores (σ Mises (MPa)) | 430 | 430 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
| rbs | curva: pico (|y| máx.) | 434.2191 | 434.2191 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
| rbs | curva: último x | -0.0672 | -0.0672 | 0 | — | referencia precalculada: oraculo/rbs_ciclico.bin (cíclico) |
