# Pronóstico semanal de casos de dengue en el Perú (2000 a 2025)

Proyecto final del curso de Forecasting de la Maestría (UNI).

**Integrantes:** Carlos Alex Nina Guardapuclla, Wendy Barrionuevo, Luishiño Solis Fernandez y Anthony Huaccachi Alamo.

## Índice

1. [De qué trata](#de-qué-trata)
2. [Datos](#datos)
3. [Fases del proyecto](#fases-del-proyecto)
4. [Técnicas y arquitectura](#técnicas-y-arquitectura)
5. [Cómo leer las métricas](#cómo-leer-las-métricas)
6. [Resultados por escenario](#resultados-por-escenario)
7. [Mejor modelo](#mejor-modelo)
8. [Pronóstico 2026](#pronóstico-2026)
9. [Conclusiones](#conclusiones)
10. [Recomendaciones](#recomendaciones)
11. [Limitaciones](#limitaciones)
12. [Cómo ejecutarlo](#cómo-ejecutarlo)

## De qué trata

El dengue llega cada año con las lluvias, pero algunos años se convierte en epidemia, como en 2023 y 2024. Los hospitales y las oficinas regionales de salud necesitan saber con anticipación cuántos casos vendrán para preparar camas, personal, brigadas de fumigación e insumos.

Este proyecto pronostica los casos semanales de dengue para tres decisiones concretas:

| Escenario | Pregunta de negocio | Qué se pronostica | Horizonte |
|---|---|---|---|
| A. Camas | ¿Cuántas camas reservar? | Casos hospitalizables a nivel nacional (con signos de alarma y graves) | 1 a 4 semanas |
| B. Prevención | ¿Cuándo enviar brigadas? | Casos totales a nivel nacional | 8 semanas (configurable a 15) |
| C. Departamentos | ¿Dónde actuar primero? | Casos totales en los 5 departamentos con más casos | 8 semanas |

Los 5 departamentos son Piura, Loreto, Ucayali, La Libertad y Lambayeque.

## Datos

* **Fuente:** [Vigilancia Epidemiológica de dengue](https://www.datosabiertos.gob.pe/dataset/vigilancia-epidemiol%C3%B3gica-de-dengue), Plataforma Nacional de Datos Abiertos del Perú.
* **Responsable:** CDC Perú (Centro Nacional de Epidemiología, Prevención y Control de Enfermedades del MINSA). Los datos vienen de la Red Nacional de Epidemiología (RENACE), que reúne más de 10 mil establecimientos de salud y se actualiza cada semana.
* **Descarga directa:** [datos_abiertos_vigilancia_dengue_2000_2025.csv](https://www.datosabiertos.gob.pe/dataset/vigilancia-epidemiol%C3%B3gica-de-dengue/resource/79e21c8d-3a94-4ac5-b234-bace71fe9675)
* **Tamaño:** 1,065,274 casos individuales del 2000 al 2025, que se agregan por semana epidemiológica.

Cada fila es un caso notificado. Estas son las columnas:

| Campo | Qué contiene |
|---|---|
| departamento, provincia, distrito | Lugar probable de infección |
| enfermedad, diagnostic | Diagnóstico vigilado y código CIE 10 (sin signos de alarma, con signos de alarma o grave) |
| ano, semana | Año y semana epidemiológica de inicio de síntomas (en el notebook, `ano` pasa a `anio`) |
| tipo_dx | Confirmado (C), probable (P) o sospechoso (S) |
| diresa | Dirección regional de salud que notifica |
| ubigeo, localcod | Códigos INEI del distrito y de la localidad |
| edad, tipo_edad, sexo | Edad en años, meses o días, y sexo del paciente |

Según la fuente, los datos son provisionales y pueden corregirse en publicaciones posteriores.

La limpieza se hizo con reglas de negocio y sin borrar casos, porque eliminar todo lo dudoso habría quitado el 23.4 % de los datos. Estas son las reglas:

* Las semanas 53 mal asignadas se reubican por fecha.
* Las edades imposibles se imputan con la mediana del departamento.
* Las localidades vacías quedan como "SIN LOCALIDAD".
* La severidad antes de 2011 se marca como "no medido" y no como cero.

Cada regla tiene un interruptor en el notebook para elegir entre imputar o eliminar.

## Fases del proyecto

| Fase | Qué se hizo |
|---|---|
| 1. Problema de negocio | Se definieron los escenarios, el usuario de cada pronóstico, el horizonte y las métricas. |
| 2. Datos y limpieza | Auditoría de calidad, limpieza por reglas de negocio y armado de la serie semanal. |
| 3. Análisis exploratorio | Tendencia, estacionalidad, anomalías y ciclo anual (STL, ACF y Fourier). El periodo de Test se reservó antes de explorar. |
| 4. Validación temporal | Corte en Train (2000 a 2021), Validation (2022 a 2023) y Test (2024 a 2025), con 50 pronósticos simulados y controles automáticos contra fuga de información. |
| 5. Feature engineering | Variables de tendencia, momentum, propagación, severidad y estacionalidad, todas calculadas solo con el pasado. |
| 6 y 7. Modelos | Dos referencias, cuatro modelos estadísticos y dos de Machine Learning, comparados bajo el mismo protocolo. |
| 8. Diagnóstico de residuos | Se revisó si los errores tienen patrones que el modelo no capturó. |
| 9. Intervalos de predicción | Rangos del 90 % y 95 % calibrados con los errores reales y revisión de su cobertura. |
| 10. Reentrenamiento y pronóstico 2026 | Se eligió el modelo de producción por serie, se reentrenó con todos los datos y se pronosticó 2026. |

## Técnicas y arquitectura

```
CSV de casos ──► limpieza por reglas ──► serie semanal por departamento
                                                  │
                     ┌────────────────────────────┴───────────────────────┐
            modelos locales (uno por serie)                  modelos globales (uno para todas)
     Naive, Seasonal Naive 52, ETS, Theta,                   XGBoost y LightGBM con
     ARIMA (1,1,1) y SARIMAX con Fourier                     variables relativas al nivel
                     └────────────────────────────┬───────────────────────┘
                                                  │
                   walk forward: 25 pronósticos en Validation y 25 en Test
                                                  │
                  selección por WAPE ──► intervalos 90 y 95 % ──► reentrenamiento ──► 2026
```

* **Modelos locales:** los estadísticos se ajustan por separado para cada serie.
* **Modelos globales:** XGBoost y LightGBM aprenden de 19 series a la vez (18 departamentos y el total nacional). Así, lo que aprenden de un brote en Piura les sirve para Loreto.
* **Pronóstico directo:** cada horizonte (1, 2, 3 semanas, etc.) tiene su propio pronóstico. El error no se arrastra de una semana a otra.
* **Variables relativas:** las variables describen cambios ("subió 30 %") en lugar de cantidades ("hubo 500 casos"). Por eso el modelo puede proyectar epidemias más grandes que las del entrenamiento.
* **Fourier:** dos pares de seno y coseno representan el ciclo anual del dengue. Se apagan con `USAR_FOURIER = False`.
* **Sin fuga de información:**
  * Los controles automáticos y el embargo garantizan que nunca se entrene con datos del periodo evaluado.
  * La correlación máxima entre una variable y el objetivo fue 0.265.
* **Intervalos conformales:** los rangos de incertidumbre salen de los errores reales en Validation y no de un supuesto teórico.

## Cómo leer las métricas

| Métrica | Lectura simple |
|---|---|
| **WAPE** (principal) | Porcentaje de error sobre el total de casos. Un WAPE de 0.27 significa que el modelo se equivocó en 27 de cada 100 casos. Menos es mejor. |
| MAE | Error promedio en casos por semana. |
| MASE | Compara contra repetir la semana anterior en los años de entrenamiento. Sale alto en Test porque 2024 y 2025 tuvieron epidemias mucho mayores que las de entrenamiento. Sirve para comparar modelos entre sí. |
| Sesgo | Positivo indica que el modelo pronostica de más y negativo que se queda corto. Para camas, un sesgo leve positivo es preferible. |
| Cobertura | Qué porcentaje de las semanas reales cayó dentro del rango del 90 % o 95 %. |

**Validation** es el periodo donde se elige el modelo. **Test** es el examen final, que se mira una sola vez.

## Resultados por escenario

### Escenario A: camas hospitalarias (1 a 4 semanas)

| Modelo | WAPE Validation | WAPE Test | Error medio (casos por semana) | Sesgo |
|---|---|---|---|---|
| **XGBoost** | 0.214 | **0.266** | 87.5 | +5.6 % |
| LightGBM | **0.212** | 0.295 | 97.1 | +7.0 % |
| ETS | 0.299 | 0.302 | 99.3 | +4.0 % |
| SARIMAX Fourier | 0.299 | 0.321 | 105.7 | -2.7 % |
| Theta | 0.298 | 0.340 | 111.8 | +1.5 % |
| Naive (referencia) | 0.292 | 0.346 | 113.7 | +1.7 % |
| ARIMA | 0.300 | 0.361 | 118.8 | +1.3 % |
| Seasonal Naive 52 (referencia) | 0.702 | 1.542 | 507.2 | +71.1 % |

* **Lectura:** XGBoost se equivoca en unos 27 de cada 100 casos hospitalizables, frente a 35 del modelo ingenuo. Son **23 % menos error**.
* **Sesgo:** pronostica un poco de más, y eso es lo deseable para no quedarse sin camas.
* **Selección:** LightGBM ganó en Validation por muy poco, pero XGBoost generalizó mejor en Test. Con el backtest completo de 2022 a 2025, el elegido para producción es XGBoost, con un WAPE de **0.238**.
* **Resultado:** es el mejor del proyecto. A pocas semanas, la dinámica reciente es muy informativa y el Machine Learning la aprovecha bien.

### Escenario B: prevención nacional (8 semanas)

| Modelo | WAPE Validation | WAPE Test | Sesgo |
|---|---|---|---|
| XGBoost | **0.287** | 0.526 | +8.7 % |
| LightGBM | 0.297 | 0.526 | +12.7 % |
| SARIMAX Fourier | 0.404 | 0.435 | -24.9 % |
| **ETS** | 0.435 | **0.418** | -7.8 % |
| Theta | 0.448 | 0.429 | -12.3 % |
| ARIMA | 0.532 | 0.574 | -17.0 % |
| Naive (referencia) | 0.532 | 0.642 | +3.2 % |
| Seasonal Naive 52 (referencia) | 0.683 | 1.701 | +73.0 % |

* **Lectura:** a 8 semanas el problema es mucho más difícil.
* **Cambio de ganador:** XGBoost ganó en Validation, pero en Test **ETS y Theta fueron más estables**, con un error de 42 a 43 de cada 100 casos.
* **Por qué:** a horizontes largos, el Machine Learning extrapola de más cuando cambia el régimen epidémico. Los estadísticos siguen mejor la forma de la temporada.
* **Frente a la referencia:** todos los modelos superan al Naive, que tiene un WAPE de 0.642.

### Escenario C: top 5 departamentos (8 semanas)

| Departamento | Mejor modelo en Test | WAPE Test | Modelo para producción | WAPE backtest 2022 a 2025 |
|---|---|---|---|---|
| Loreto | LightGBM | **0.300** | LightGBM | **0.349** |
| Lambayeque | Theta | 0.331 | XGBoost | 0.496 |
| Piura | Theta | 0.518 | SARIMAX Fourier | 0.491 |
| Ucayali | SARIMAX Fourier | 0.638 | SARIMAX Fourier | 0.401 |
| La Libertad | Theta | 0.628 | Theta | 0.587 |

* **Lectura:** no hay un modelo único que gane en todos los departamentos.
* **Loreto:** tiene transmisión casi todo el año y el ML global funciona bien, con 30 de cada 100 casos de error.
* **Costa norte (Piura, Lambayeque y La Libertad):** los brotes son explosivos y concentrados, así que el error sube.
* **Selección:** el modelo de producción de cada departamento se eligió con el backtest de 2022 a 2025, que cubre dos epidemias y da una elección más estable que un solo periodo.

### Intervalos de predicción

| Escenario | Cobertura real del 90 % | Cobertura real del 95 % |
|---|---|---|
| Camas | 75 % | 83 % |
| Prevención | 64 % | 69 % |

En Test, los rangos cubrieron menos de lo prometido porque las epidemias de 2024 fueron más grandes que las de calibración. Por eso, el pronóstico final calibra los intervalos con los datos de 2022 a 2025.

## Mejor modelo

**XGBoost global para el escenario de camas**, con un WAPE de 0.266 en Test y de 0.238 en el backtest. Su error es 23 % menor que el del modelo ingenuo, tiene un sesgo leve hacia arriba y sus residuos no muestran patrones pendientes (Ljung Box con p igual a 0.65).

Para la prevención a 8 semanas, la opción más confiable fue **ETS**, con un WAPE de 0.418 en Test.

## Pronóstico 2026

* **Camas:** entre 44 y 47 camas ocupadas por dengue en las primeras semanas de enero de 2026. El límite superior del 90 % llega a 114.
* **Prevención:** los casos totales pasan de unos 380 a unos 550 por semana entre enero y febrero de 2026. Es el inicio de la temporada de lluvias, con un rango amplio que exige vigilancia.

## Conclusiones

1. **El horizonte decide el modelo.**
   * A 1 a 4 semanas gana el Machine Learning global.
   * A 8 semanas son más estables los modelos estadísticos.
2. **Las variables relativas al nivel funcionan.** Junto con las variables extraídas del dataset (distritos con casos, severidad y momentum), permitieron pronosticar epidemias récord sin fuga de información.
3. **Cada departamento necesita su propio modelo.** No existe un ganador único.
4. **Validar con un solo periodo es riesgoso.** El backtest con dos epidemias dio una selección más estable.
5. **El ciclo anual está confirmado.** Fourier encontró un ciclo de 52 semanas, y por eso el modelo lo usa. Se puede desactivar sin romper el flujo.

## Recomendaciones

* **Hospitales:** usar XGBoost a 4 semanas y reservar camas según el límite superior del intervalo del 90 %.
* **Prevención:** combinar ETS y Theta con el Machine Learning, y activar las brigadas cuando el límite superior del 95 % supere el umbral de alerta.
* **Mantenimiento:**
  * Reentrenar cada semana con la semana cerrada.
  * Revisar cada mes si los intervalos cubren lo prometido.

## Limitaciones

* **Estancia hospitalaria:** el supuesto de 4 días debe validarse con egresos hospitalarios reales.
* **Variables externas:** no se incluyeron clima ni población. El estudio de referencia sugiere sumar el índice costero ICEN, la temperatura, las lluvias y la incidencia por habitante.
* **Intervalos:** quedaron estrechos frente a epidemias sin precedentes.
* **Horizonte largo:** a 8 o 15 semanas falta probar un ensamble de modelos.
* **Retraso de notificación:** podría afectar las últimas semanas en tiempo real.

## Cómo ejecutarlo

1. Abrir `FORECASTING_PROYECTO_FINAL_DENGUE.ipynb` en Google Colab.
2. Descargar el CSV desde el enlace de la sección [Datos](#datos), subirlo a `/content/` en Colab y ajustar `ruta_datos` en la Actividad 2.2 si el nombre del archivo es distinto. El dataset no se incluye en este repositorio por su tamaño.
3. Ejecutar todo. Tarda unos pocos minutos.

Los parámetros del negocio (horizontes, Fourier, días de estancia y número de departamentos) se cambian en la celda de configuración de la Fase 2.

**Artículo de referencia:** [PLOS Neglected Tropical Diseases](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0012596)
