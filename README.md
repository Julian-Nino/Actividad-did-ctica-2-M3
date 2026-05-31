# Simulación de Colas Bancarias

Este proyecto contiene un cuaderno de Jupyter que implementa una simulación de eventos discretos para modelar la atención de clientes en una sucursal bancaria.

## Archivo principal

- `Untitled5.ipynb` — cuaderno con la implementación de la simulación del banco, gráficos de resultados y conclusiones.

## Objetivo

El notebook simula un día de operación de un banco con 3 cajeros y dos tipos de transacciones:
- Retiros (~70% de la demanda)
- Pagos y consignaciones (~30% de la demanda)

La simulación utiliza:
- llegadas de clientes con distribución exponencial
- tiempos de servicio exponenciales
- perfiles de usuario con tiempos distintos (rápido, normal, lento y muy lento)
- múltiples réplicas (Monte Carlo) para obtener métricas más confiables

## Contenido del cuaderno

1. Definición de clases y métodos para la simulación bancaria.
2. Generación de clientes, atención por cajero y manejo de cola.
3. Ejecución de 10 réplicas independientes.
4. Cálculo de métricas clave:
   - tiempo promedio de servicio por cajero
   - promedio diario de clientes por tipo
   - distribución de tiempos de espera
   - proporción de demanda entre retiros y pagos
5. Visualización de resultados con gráficos.
6. Conclusiones operativas y recomendaciones.

## Cómo usarlo

1. Abrir `Untitled5.ipynb` en Jupyter Notebook o JupyterLab.
2. Ejecutar todas las celdas en orden.
3. Revisar los gráficos y el resumen analítico generado al final.

## Requisitos

- Python 3.x
- numpy
- pandas
- matplotlib
- seaborn

Puedes instalar las dependencias con:

```bash
pip install numpy pandas matplotlib seaborn
```

## Notas

- El cuaderno actualmente usa un nombre de archivo genérico (`Untitled5.ipynb`). Si deseas, puedes renombrarlo para que refleje mejor su propósito, por ejemplo: `simulacion_cola_bancaria.ipynb`.
- La simulación tiene una estructura básica y puede ampliarse para incluir:
  - más cajeros
  - horarios de atención variables
  - prioridades por tipo de transacción
  - estadísticas adicionales de desempeño
