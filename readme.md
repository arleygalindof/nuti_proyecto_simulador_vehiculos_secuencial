# Simulador de Tráfico Basado en Agentes (ABM) - Versión Secuencial

## Descripción
Este proyecto implementa un Modelo Basado en Agentes (ABM) para simular el comportamiento de vehículos en una rejilla urbana bidireccional. El objetivo es establecer la línea base de rendimiento para evaluar posteriormente las mejoras obtenidas mediante computación paralela.

## Características del Modelo
- **Entorno:** Representación matricial con celdas transitables, muros e intersecciones.
- **Autonomía:** Cada agente posee un vector de dirección, estado (activo, detenido, colisionado) y lógica de decisión.
- **Dinámica:** Manejo de semáforos estocásticos y detección de colisiones frontales y laterales.

## Requisitos
- Compilador GCC.
- Librerías estándar de C (`stdio.h`, `stdlib.h`, `time.h`).

## Compilación y Ejecución
1. Compilar el código:
   ```bash
   gcc main.c grid.c traffic_lights.c agents.c visual.c -o traffic_sim -fopenmp
