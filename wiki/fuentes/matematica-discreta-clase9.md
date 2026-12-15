---
titulo: "Matemática Discreta — Clase 9: Inducción matemática (ejercicios)"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, demostraciones, apunte]
aliases: ["Matemática Discreta — Clase 9: Inducción matemática (ejercicios)"]
---

# Matemática Discreta — Clase 9: Inducción matemática (ejercicios)

> **Origen**: `Clase 9.pdf` (5 páginas, escaneo con CamScanner). Solo contiene resoluciones a mano, sin teoría impresa. Archivado en `raw/assets/Matemática Discreta/`.

Siete demostraciones por inducción completa con el esquema base → hipótesis inductiva (HI) → tesis inductiva (TI). Ver [[conceptos/induccion-matematica]].

| Ejercicio | Afirmación | Truco del paso inductivo |
|---|---|---|
| a | Σᵢ₌₁ⁿ i = n(n+1)/2 | Separar el último término y sacar factor común (h+1) |
| b | Σᵢ₌₁ⁿ 2ⁱ = 2ⁿ⁺¹ − 2 | 2ʰ⁺¹ − 2 + 2ʰ⁺¹ = 2·2ʰ⁺¹ − 2 |
| c | Σᵢ₌₁ⁿ 3/4ⁱ = (4ⁿ − 1)/4ⁿ | Denominador común 4ʰ⁺¹ |
| d | Σᵢ₌₁ⁿ i·i! = (n+1)! − 1 | (h+1)!·(1 + h + 1) = (h+2)! (definición de factorial) |
| e | 7ⁿ − 1 = 6q | Sumar y restar 7, o escribir 7 = 6 + 1 |
| f | 5ⁿ − 2ⁿ = 3q | Sumar y restar 5·2ʰ: 5(5ʰ − 2ʰ) + 2ʰ(5 − 2) |
| g | 4ⁿ > n + 5 para n ≥ 2 | Base en n = 2; 4ʰ⁺¹ > 4(h+5) = 4h + 20 > h + 6 |

En g hay varios intentos tachados antes de la cadena de desigualdades correcta. Vale como ejemplo de que en las desigualdades conviene **encadenar** a partir de la HI y no despejar. Las resoluciones finales son correctas. En f aparece un desliz menor de escritura (3ʰ en lugar de 2ʰ) que se corrige en la línea siguiente.

Clase anterior: [[fuentes/matematica-discreta-clase7-8]].
