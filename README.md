# Análisis de Diabetes

Proyecto de análisis de datos y machine learning centrado en la detección de diabetes a partir de variables clínicas. Este repositorio sirve como espacio de trabajo para exploración, preparación de datos, entrenamiento de modelos y documentación de resultados.

## Estado del proyecto

Este proyecto está actualmente **en proceso**.

La base del análisis y del entrenamiento ya está planteada, pero todavía hay aspectos metodológicos que deben mejorarse antes de considerarlo cerrado o listo para producción. En particular, hay puntos pendientes relacionados con:

- posible **data leakage** en el flujo de modelado
- revisión del preprocesamiento
- validación más robusta de los resultados
- organización progresiva del código y los artefactos del proyecto

Por ese motivo, el repositorio se publica como un trabajo en desarrollo.

## Objetivo

El objetivo del proyecto es analizar un conjunto de datos de diabetes y construir un flujo de trabajo reproducible que permita:

- explorar las variables clínicas relevantes
- preparar los datos para modelado
- entrenar y evaluar modelos de clasificación
- identificar limitaciones del enfoque actual y proponer mejoras

## Dataset

El conjunto de datos principal se encuentra en:

- `data/raw/diabetes.csv`

Las variables utilizadas en el análisis son:

- `Pregnancies`
- `Glucose`
- `BloodPressure`
- `SkinThickness`
- `Insulin`
- `BMI`
- `DiabetesPedigreeFunction`
- `Age`
- `Outcome`

## Tecnologías utilizadas

El proyecto trabaja actualmente con las siguientes librerías:

- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `jupyter`

## Estructura del proyecto

- `data/raw`: datos originales sin procesar
- `data/processed`: datos procesados o preparados para análisis/modelado
- `notebooks`: notebooks para exploración, experimentos y entrenamiento
- `src`: código fuente reutilizable del proyecto
- `models`: modelos entrenados y artefactos generados
- `reports`: resultados, visualizaciones y reportes
- `docs`: documentación adicional
- `tests`: pruebas automatizadas
- `scripts`: scripts auxiliares

## Cómo ejecutar el proyecto

1. Clona este repositorio.
2. Crea y activa un entorno virtual.
3. Instala las dependencias:

```bash
pip install -r requirements.txt
```

4. Abre Jupyter Notebook o Jupyter Lab.
5. Ejecuta el notebook principal disponible en `notebooks/entrenamiento.ipynb`.

## En qué punto está ahora

Actualmente el repositorio incluye la estructura base del proyecto y un notebook de entrenamiento sobre el que se está iterando. El foco en esta etapa no es solo obtener métricas, sino también corregir problemas metodológicos para que los resultados sean más fiables.

## Mejoras pendientes

- corregir riesgos de data leakage en el pipeline
- separar de forma más estricta entrenamiento, validación y prueba
- formalizar mejor el preprocesamiento de variables
- añadir más trazabilidad a los experimentos
- incorporar más pruebas y validaciones del flujo
- documentar mejor decisiones, resultados y limitaciones

## Aviso importante

Los resultados actuales deben interpretarse como parte de un proceso de aprendizaje y desarrollo. Aunque el proyecto ya permite explorar datos y entrenar modelos, todavía no representa una solución final ni un sistema listo para uso real.

## Próximos pasos

- refactorizar el flujo de entrenamiento para evitar fugas de información
- mover lógica reutilizable desde notebooks hacia `src`
- guardar artefactos y métricas de manera más ordenada
- ampliar la documentación técnica del proyecto

## Autor

Proyecto personal de práctica y mejora en ciencia de datos y machine learning aplicado al análisis de diabetes.
