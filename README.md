# MIPS 32 bits multiciclo – Proyecto final de Arquitectura de Computadoras (CUCEI)

Modalidad A (FPGA DE10-Lite). Este README fusiona la **guía de ejecución** y el **reporte de resultados, trazas y conclusiones** del estado actual del proyecto.

## 1. Estado actual

| Componente | Estado | Evidencia |
|---|---|---|
| FSM multiciclo + ALU Control (tabla fusionada) | Diseñado | `DOCS/control_fsm_alu_control.md` |
| `MIPS_Top` solo tipo R (add, sub, and, or, slt) | Escrito, **pendiente de simular** | `RTL/`, `VERIF/tb_MIPS_Top_R.v` |
| `DE10_Top` (paso por etapa/instrucción, displays y LEDs) | Escrito, **pendiente de sintetizar y probar en tarjeta** | `RTL/DE10_Top.v`, `DOCS/DE10_Top_pins.qsf` |
| Tipo I (addi, ori, lw, sw, beq) y J | **Pendiente** | – |
| Ensamblador completo (diagnósticos, etiquetas) | **Pendiente** (hoy: generador del programa de prueba) | `SRC/gen_prog_R.py` |
| Prototipo Arkanoid en MARS (ISA mínima) | Verificado con simulador propio en Python; **pendiente de correr en MARS** | `SRC/arkanoid_mars.asm`, `VERIF/arkanoid_check.py` |

> Todo lo marcado "esperado" abajo es resultado calculado a mano o con modelo; **no** es una salida observada del RTL. Reemplacen esas columnas con la salida real de `vvp` y de la tarjeta antes de entregar.

## 2. Estructura

```
RTL/    Verilog: MIPS_Top, control_fsm, alu_control, alu, regfile, imem, DE10_Top, de10_utils
SRC/    programas no Verilog: prog_R.hex/.lst, gen_prog_R.py, arkanoid_mars.asm
VERIF/  tb_MIPS_Top_R.v, arkanoid_check.py
DOCS/   control_fsm_alu_control.md, DE10_Top_pins.qsf, evidencias
```

## 3. Pasos para reproducir

### 3.1 Generar la imagen de memoria
```
python3 SRC/gen_prog_R.py        # escribe SRC/prog_R.hex (1 byte por línea, big-endian) y SRC/prog_R.lst
```

### 3.2 Simular el tipo R (desde la raíz del repo)
```
iverilog -o sim RTL/MIPS_Top.v RTL/control_fsm.v RTL/alu_control.v RTL/alu.v RTL/regfile.v RTL/imem.v VERIF/tb_MIPS_Top_R.v
vvp sim                          # imprime la traza por ciclo y PASS/FAIL
gtkwave VERIF/tb_MIPS_Top_R.vcd  # formas de onda (opcional)
```
Requisitos: Icarus Verilog (o cualquier simulador Verilog-2001) y Python 3.

### 3.3 Programar la DE10-Lite (Quartus)
1. Crear un proyecto en una carpeta hermana de `RTL/` e importar `DOCS/DE10_Top_pins.qsf` (verifiquen los pines contra el manual de la DE10-Lite).
2. Copiar `SRC/prog_R.hex` a la carpeta del proyecto (el parámetro `INIT_FILE` de `DE10_Top` es `prog_R.hex`).
3. Compilar y programar por USB-Blaster.

Controles en la tarjeta:

| Control | Función |
|---|---|
| KEY[0] | Reset |
| KEY[1] | Paso |
| SW[0] | 0 = paso manual · 1 = continuo |
| SW[1] | (manual) 0 = una etapa por paso · 1 = una instrucción por paso |
| SW[3:2] | (continuo) 1 Hz / 4 Hz / 16 Hz / 50 MHz |
| SW[9:8] | HEX3..0 muestra: 00 PC · 01 IR[31:16] · 10 IR[15:0] · 11 ALUOut |
| HEX4 | Estado: 0 F0 · 1 F1 · 2 F2 · 3 F3 · 4 DEC · 5 EX_R · 6 WB_R · F HALT |
| HEX5 | Falla: 0 ninguna · 1 PC inválido · 2 opcode ilegal · 3 funct ilegal (punto = HALT) |
| LEDR | [3:0] estado · [4] instrucción en curso · [5] ciclo habilitado · [6] modo continuo · [8:7] falla · [9] HALT |

### 3.4 Arkanoid en MARS
1. Settings: desactivar *Delayed branching*.
2. Tools → Bitmap Display: unidad 8×8, pantalla 256×256, base `$gp` (0x10008000); *Connect to MIPS*.
3. Tools → Keyboard and Display MMIO Simulator; *Connect to MIPS*.
4. Abrir `SRC/arkanoid_mars.asm`, ensamblar y ejecutar. Teclas: `a` izquierda, `d` derecha, `q` salir. Ajustar `DELAY` si va muy rápido o lento.
5. Verificación sin MARS: `python3 VERIF/arkanoid_check.py bot 3` (o `idle`).

## 4. Resultados

### 4.1 Prueba tipo R (esperado)
Programa `SRC/prog_R.lst`, con `$t0 = 5` y `$t1 = 3` precargados por el testbench.

| Instrucción | Palabra | Resultado esperado | Observado |
|---|---|---|---|
| add $t2,$t0,$t1 | 01095021 | $t2 = 8 | _pendiente_ |
| sub $t3,$t0,$t1 | 01095823 | $t3 = 2 | _pendiente_ |
| and $t4,$t0,$t1 | 01096024 | $t4 = 1 | _pendiente_ |
| or $t5,$t0,$t1 | 01096825 | $t5 = 7 | _pendiente_ |
| slt $t6,$t1,$t0 | 0128702A | $t6 = 1 | _pendiente_ |
| slt $t7,$t0,$t1 | 0109782A | $t7 = 0 | _pendiente_ |
| add $zero,$t0,$t1 | 01090021 | $0 sigue en 0 | _pendiente_ |
| sub $s0,$t1,$t0 | 01288023 | $s0 = 0xFFFFFFFE | _pendiente_ |
| slt $s1,$s0,$t1 | 0209882A | $s1 = 1 (comparación con signo) | _pendiente_ |
| (palabra 0x00000000) | 00000000 | HALT, falla 3 (funct ilegal), PC = 40 | _pendiente_ |

Se esperan 7 ciclos por instrucción: 9 × 7 + 6 (F0–F3, DEC, EX_R de la palabra vacía) = **69 ciclos** hasta entrar a HALT.

### 4.2 Arkanoid (observado en el simulador Python; `DELAY` reducido)
214 instrucciones (856 bytes), todas del conjunto mínimo.

| Escenario | Pasos | Ladrillos | Vidas | Resultado |
|---|---|---|---|---|
| Sin teclas (`idle`) | 17 685 | 49 | 0 | pierde (0) |
| Bot, semilla 3 | 207 769 | 0 | 3 | gana (1) |
| Bot, semilla 2 | 488 454 | 0 | 3 | gana (1) |
| Bot, semilla 1 | 490 472 | 0 | 3 | gana (1) |
| Bot, semilla 6 | 795 578 | 0 | 3 | gana (1) |
| Bot, semillas 4 y 5 | > 30 000 000 | – | – | no termina (órbita del bot) |

Correcciones encontradas al verificar: (1) con movimiento solo diagonal, la paridad de x+y dejaba la mitad de los ladrillos inalcanzables, así que la pala y el techo rebotan en vertical; (2) tras golpear un ladrillo la bola se dibujaba encima de otro y lo borraba sin contarlo, así que ahora se queda un ciclo en su casilla.

## 5. Trazas

Instrucción tipo R: `add $t2,$t0,$t1` = `0x01095021`, con `$t0 = 5`, `$t1 = 3`, PC inicial 0. Los valores son los que quedan **después** del flanco que termina cada ciclo (esperado).

Campos: opcode `000000` · rs = 8 · rt = 9 · rd = 10 · shamt = 0 · funct = `0x21`.

| Ciclo | Estado | Control activo | PC | PC_IR | IR | A | B | ALUOut | Efecto |
|---|---|---|---|---|---|---|---|---|---|
| antes | – | – | 0 | 0 | 0x00000000 | 0 | 0 | 0 | $t2 = 0 |
| 1 | F0 | IRWrite(0), PCIRWrite | 0 | 0 | 0x01XXXXXX | – | – | – | lee ROM[0] = 01 |
| 2 | F1 | IRWrite(1) | 0 | 0 | 0x0109XXXX | – | – | – | lee ROM[1] = 09 |
| 3 | F2 | IRWrite(2) | 0 | 0 | 0x010950XX | – | – | – | lee ROM[2] = 50 |
| 4 | F3 | IRWrite(3), PCWrite (PC+4) | 4 | 0 | 0x01095021 | – | – | – | lee ROM[3] = 21 |
| 5 | DEC | ALUSrcA=0, ALUSrcB=11, ALUOp=00 | 4 | 0 | 0x01095021 | 5 | 3 | 0x00014088 | A←R[8], B←R[9] (ALUOut sin uso en R) |
| 6 | EX_R | ALUSrcA=1, ALUSrcB=00, ALUOp=10 → ALUControl 0010 | 4 | 0 | 0x01095021 | 5 | 3 | 8 | A + B |
| 7 | WB_R | RegWrite, RegDst=1 | 4 | 0 | 0x01095021 | 5 | 3 | 8 | R[10] ← 8 |
| después | F0 | – | 4 | 0 | 0x01095021 | – | – | 8 | $t2 = 8 |

Pendientes para cumplir la consigna: traza de una instrucción **I** (p. ej. `ori` con `0xFFFF`, que debe dar `0x0000FFFF`) y de una **J**, más una traza anotada por integrante (`VERIF/`).

## 6. Conclusiones

- **Equipo:** la FSM de 7 estados con búsqueda de 4 bytes permite usar memorias de un byte por lectura y un solo reloj con habilitaciones, lo que facilita el paso por etapa en la tarjeta.
- **Equipo:** simular antes de sintetizar y verificar el Arkanoid con un modelo externo encontró errores de lógica (paridad, borrado de ladrillos) que no se verían leyendo el código.
- **Límites actuales:** solo está implementado el tipo R; el ensamblador es un generador del programa de prueba; el algoritmo final (ciclo, decisión, `lw`/`sw`) requiere tipo I y J.
- **Conclusión individual** (cada integrante, sin IA): _nombre · contribución enlazada a commit · decisión o corrección propia · traza anotada_.

## 7. Siguientes pasos

1. Ejecutar `vvp sim` y completar la columna "Observado" de 4.1 con la salida real.
2. Agregar tipo I (`addi`, `ori`, `lw`, `sw`, `beq`) y J a la FSM y a `MIPS_Top`, con `ExtOp` en 0 para `ori`.
3. Escribir el ensamblador con diagnósticos por línea y etiquetas hacia adelante y atrás.
4. Elegir el algoritmo (búsqueda binaria, selección o frecuencia) y probar tres entradas, una de borde.
5. Publicar el reporte (GitHub Pages, Vercel o Netlify) y fijar la etiqueta de la versión evaluable.

## 8. Declaración de uso de IA

| Módulo | Herramienta | Propósito | Aportes incorporados/descartados | Comprobación |
|---|---|---|---|---|
| FSM, `MIPS_Top`, `DE10_Top`, tabla de control, Arkanoid, este README | Claude (Anthropic) | Generar borradores | _completar por el equipo_ | Simulación Python del Arkanoid; **RTL aún sin simular** |

Citar el código y los materiales externos con sus licencias (Patterson y Hennessy, cap. 4; MIPS 101; MIPS32 vol. II).
