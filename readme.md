# 🚗 Simulación de Tráfico Urbano (Versión Secuencial)

## 📌 Descripción

Este proyecto implementa una simulación basada en agentes (ABM) para modelar el comportamiento del tráfico urbano en una rejilla bidimensional.

Cada vehículo actúa como un agente autónomo que interactúa con:

* Otros vehículos
* Semáforos
* La estructura del entorno

---

## 🧠 Modelo del sistema

### 🗺️ Entorno

* Representado como una matriz 2D
* Tipos de celdas:

  * `.` → Calle transitable
  * `+` → Intersección con semáforo
  * `#` → Zona no transitable

---

### 🚗 Vehículos

Cada vehículo tiene:

* Posición `(fila, columna)`
* Dirección (`UP`, `DOWN`, `LEFT`, `RIGHT`)
* Estado:

  * Movimiento (🟢)
  * Detenido (🔴)

---

### 🚦 Semáforos

* Ubicados en intersecciones (`+`)
* Alternan entre:

  * Paso horizontal
  * Paso vertical
* Cambian cada cierto número de iteraciones

---

## ⚙️ Lógica de simulación

En cada iteración:

1. Se actualizan los semáforos
2. Cada vehículo:

   * Intenta avanzar
   * Se detiene si:

     * Hay otro vehículo
     * El semáforo está en rojo
     * La vía es inválida
   * Puede cambiar dirección en intersecciones

---

## 🧩 Arquitectura

El sistema está dividido en módulos:

* `main.c` → Control de ejecución
* `grid.c` → Carga del entorno
* `traffic_lights.c` → Lógica de semáforos
* `agents.c` → Lógica de vehículos
* `visual.c` → Visualización

---

## ▶️ Compilación

```bash
gcc main.c grid.c traffic_lights.c agents.c visual.c -o traffic_sim
```

---

## ▶️ Ejecución

```bash
./traffic_sim <num_vehiculos> <archivo_grid> [steps]
```

Ejemplo:

```bash
./traffic_sim 100 mapa.txt 500
```

---

## 👁️ Visualización

* `^ v < >` indican dirección del vehículo
* 🟢 Verde → en movimiento
* 🔴 Rojo → detenido

---

## ⚠️ Consideraciones

* La simulación es completamente secuencial
* Cada iteración depende del estado anterior
* Es la base para la versión paralela

---

## 🎯 Objetivo

Esta versión garantiza:

* Correctitud del modelo
* Estabilidad de la simulación
* Base sólida para paralelización

---
