# Quantum Computing — Versión extendida con diapositivas, notas y ejercicios

**Objetivo:** Comprender qué es la computación cuántica, por qué es posible, cómo funciona, qué algoritmos y arquitecturas existen, y cuál es su estado actual y futuro. Incluir material de apoyo para práctica.

## Abstract

La computación cuántica no es simplemente la próxima generación de computadoras: representa un cambio de paradigma en la forma en que entendemos y procesamos la información. Basada en los principios de la mecánica cuántica —superposición, entrelazamiento y coherencia— esta disciplina explora cómo la física a escala subatómica puede utilizarse para resolver problemas que, para las computadoras clásicas, serían prácticamente imposibles en tiempos razonables.

En esta charla exploraremos desde los fundamentos físicos hasta las aplicaciones prácticas, pasando por la programación de algoritmos cuánticos en plataformas reales. Veremos cómo un qubit, a diferencia de un bit clásico que solo puede ser 0 o 1, puede existir en una combinación de ambos estados al mismo tiempo, y cómo este fenómeno permite realizar cálculos de manera radicalmente distinta.

A lo largo de la charla, responderemos a preguntas como:
- ¿Por qué las computadoras clásicas tienen límites físicos ineludibles?
- ¿Qué problemas pueden resolverse más rápido con un computador cuántico?
- ¿Cómo se programa un algoritmo cuántico y qué hardware existe hoy en día?

---

## Syllabus

## **Módulo 1 — Introducción y motivación**

**Diapositiva:** “¿Por qué computación cuántica?”

- **Ley de Moore y límites físicos:** Los transistores no pueden reducirse indefinidamente.
- **Problemas intratables:** Factoreo, simulaciones moleculares y optimización masiva.
- **Idea clave:** Usar fenómenos cuánticos para ampliar el poder de cómputo.

**Notas:** Ejemplos como la vulnerabilidad del cifrado RSA ante el algoritmo de Shor.

**Ejercicio Qiskit:** Circuito básico con un qubit en superposición y medición.



```python
from qiskit import QuantumCircuit, Aer, execute
qc = QuantumCircuit(1, 1)
qc.h(0)
qc.measure(0, 0)
simulator = Aer.get_backend('qasm_simulator')
result = execute(qc, simulator, shots=1000).result()
print(result.get_counts())
```

---

## **Módulo 2 — Fundamentos físicos**

**Diapositiva:** “Superposición, entrelazamiento, interferencia”.

- **Superposición:** Un qubit puede estar en múltiples estados a la vez.
- **Entrelazamiento:** Qubits correlacionados más allá de lo clásico.
- **Interferencia:** Ajuste de amplitudes para reforzar o anular resultados.

1. En un algoritmo cuántico, se crean superposiciones de todos los posibles estados de entrada.
2. Las puertas cuánticas procesan todos esos estados en paralelo gracias a la naturaleza de la función de onda.
3. Se usa la interferencia para que, al final, la medición tenga alta probabilidad de dar el resultado correcto.

**Notas:** Moneda girando como analogía de superposición; guantes en cajas para entrelazamiento.

**Ejercicio Qiskit:** Crear dos qubits entrelazados.

```python
qc = QuantumCircuit(2, 2)
qc.h(0)
qc.cx(0, 1)
qc.measure([0,1], [0,1])
```

---

## **Módulo 3 — Historia**

**Diapositiva:** Línea de tiempo 1980-2025.

- **1980s:** Feynman y Deutsch proponen computación cuántica.
- **1994:** Algoritmo de Shor.
- **1996:** Algoritmo de Grover.
- **2019:** Google declara “supremacía cuántica”.

**Ejercicio:** Investigar un evento y presentarlo.

---

## **Módulo 4 — Ramas de la computación cuántica**

**Diapositiva:** Mapa visual de ramas.

- **Teoría de la información cuántica:** Análisis y comunicación de qubits.
- **Algoritmos cuánticos:** Creación de procedimientos eficientes.
- **Hardware y arquitectura:** Superconductores, iones, fotones.

**Ejercicio:** Clasificar problemas en la rama correspondiente.

---

## **Módulo 5 — Algoritmos y aplicaciones**

**Diapositiva:** Shor, Grover, QAOA.

- **Shor:** Factoreo eficiente.
- **Grover:** Búsqueda acelerada.
- **QAOA:** Optimización aproximada.

**Ejercicio Qiskit:** Simular búsqueda de Grover con 2 qubits.

---

## **Módulo 6 — Estado actual**

**Diapositiva:** Tabla de empresas y número de qubits.

- **Logros:** Más de 100 qubits en prototipos.
- **Retos:** Decoherencia, escalabilidad.
- **Aplicaciones híbridas:** Uso junto a supercomputadoras clásicas.

**Ejercicio:** Comparar dos tecnologías en pros y contras.

---

## **Módulo 7 — Empresas y modelos**

**Diapositiva:** Mapa global de empresas.

- **IBM, Google:** Qubits superconductores.
- **IonQ:** Trampas de iones.
- **D-Wave:** Annealing cuántico.

**Ejercicio:** Analizar el roadmap de una empresa.

---

## **Módulo 8 — Futuro y perspectivas**

**Diapositiva:** Escenarios futuros.

- **Corrección de errores:** Paso crítico.
- **Ventaja cuántica útil:** Problemas prácticos reales.
- **Integración:** Híbridos cuántico-clásicos.

**Ejercicio:** Proponer un caso de uso potencial.

---

**Material complementario**

- Libro: *Quantum Computation and Quantum Information* — Nielsen & Chuang.
- Qiskit Textbook.
- MIT OCW, Quantum Country.

---



