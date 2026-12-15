---
titulo: "Artefacto: Guion de defensa del TPO Nº2 (Equipo 5) — Arquitectura de Computadoras"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [artefacto-claude, arquitectura-de-computadoras, uade, tp, defensa-oral, almacenamiento]
aliases: ["Artefacto: Guion de defensa del TPO Nº2 (Equipo 5) — Arquitectura de Computadoras"]
---

# Artefacto: Guion de defensa del TPO Nº2 (Equipo 5)

> **Origen**: documento de [[entidades/claude-artifacts|Claude Artifacts]], fechado 2026-11-04 (última edición 2026-11-05). [Abrir en claude.ai](https://claude.ai/artifact/EfAwg4NbpauDHNoy13egQG) — el enlace solo funciona para el dueño.

Guion para la defensa oral (~20 minutos, 6 bloques con orador y tiempo asignados) del trabajo práctico de data center descrito en [[analisis/tp-data-center-arquitectura-computadoras]]. El escenario es un estudio de videojuegos: estaciones Unity/Premiere y Final Cut, testing por gamas, servidores, almacenamiento, red y nube. Si el docente da menos tiempo, se recorta primero el bloque 6.

## Bloques

1. **Apertura, supuestos y metodología** (2 min).
2. **Componentes**: x86 vs. ARM ([[conceptos/cisc-y-risc]]); Dell Precision 5860 para Unity/Premiere, Mac Studio M5 Max (64 GB) para Final Cut, OptiPlex 7020 para guionistas, equipos de testing por gama mínima/recomendada/ultra (4 min).
3. **Servidores**: 2 × PowerEdge R760 para la base del juego, 2 × R660 con Proxmox para CRM y eCommerce, testigo como tercer voto contra el *split-brain* (3,5 min).
4. **Almacenamiento I**: jerarquía de memoria aplicada ([[conceptos/jerarquia-y-clasificacion-de-memorias]]), NAS y no SAN ([[conceptos/nas-san-y-redes-de-almacenamiento]]), Synology RS3621xs+, [[conceptos/raid|RAID 6]], 160 TB brutos / 112 TB necesarios, cálculo de 1,26 GB/s en el peor caso (4 min).
5. **Almacenamiento II**: discos de la base de datos, "backup ≠ RAID ≠ réplica ≠ snapshot", HPE DL380 con Veeam, cinta LTO-9 ([[conceptos/cintas-lto-y-medios-de-archivo]]), política 3-2-1-1-0 (3,5 min).
6. **Red, compatibilidad, nube y cierre** (3 min).

Cierra con preguntas probables y sus respuestas, puntos débiles que el docente podría marcar y un "machete" de números clave.

## Notas

- Las respuestas marcadas "(fuera del informe)" son argumentos que no están en el TP escrito: usarlas solo si se pueden sostener.
- El guion nombra a los oradores del equipo; acá se omiten.
