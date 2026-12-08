# Análisis de Rotación de Personal

**People Analytics · Google Sheets**

Análisis de las salidas de personal de una empresa para entender quiénes se van, por qué y dónde conviene actuar para retenerlos. Incluye 39 preguntas de negocio, un puntaje de riesgo para anticipar salidas (con pesos basados en una regresión logística) y un resumen ejecutivo con seis propuestas para la gerencia, cada una con el costo de no actuar.

![Reporte con gráficos](dashboard/01-reporte-general.png)

## Ver el proyecto

- **Hoja de cálculo original (solo lectura):** [abrir en Google Sheets](https://docs.google.com/spreadsheets/d/1qT4GtB1-9LYcAnXfcYx0b5JGVC-NZ9dbTq3enHb3U_8/edit?usp=sharing)
- **Resumen ejecutivo:** [hr-employee-attrition-resumen-ejecutivo.pdf](docs/hr-employee-attrition-resumen-ejecutivo.pdf)
- **Análisis completo:** [analisis-rotacion-personal.pdf](docs/analisis-rotacion-personal.pdf)

## Pregunta de decisión

¿Dónde conviene invertir el presupuesto de retención para evitar más salidas?

## Síntesis del caso

| | |
|---|---|
| **Problema** | La empresa pierde personal sin saber quiénes se van ni por qué. Cada salida obliga a reemplazar y formar a otra persona y suma carga al equipo que queda. Cuando ocurre en los primeros años, la empresa pierde lo que invirtió en formar. |
| **KPI y línea base** | Proporción de salidas registradas: 16,1% (237 salidas sobre 1.470 empleados analizados). Las personas que se fueron cobraban en conjunto unos 13,6 millones al año (unidades monetarias de la base). |
| **Hallazgo** | Las salidas se concentran en un perfil reconocible. Las horas extra son el factor más fuerte: 30,5% de salidas entre quienes las hacen, contra 10,4% del resto. Un puntaje de riesgo identifica a 285 personas (19% de la plantilla) con 44,6% de salidas, que reúnen el 54% del total. |
| **Recomendación** | Seis acciones ordenadas por impacto. Las principales: ordenar las horas extra y los viajes, acompañar los primeros dos años y usar el puntaje de riesgo como alerta temprana. |
| **Impacto estimado** | Costo de reemplazo de las salidas registradas: entre 6,8 y 13,6 millones. Si quienes hacen horas extra tuvieran la proporción de salidas del resto, habría unas 84 salidas menos, entre 2,4 y 4,8 millones de costo evitado (techo de referencia, no una promesa). Es una estimación: las propuestas no se implementaron en una operación real. |

## Hallazgos principales

1. **Las horas extra son el factor más fuerte.** Las hacen 416 personas (28% de la plantilla): se fue el 30,5%, contra 10,4% de quienes no las hacen. Concentran el 54% de las salidas, y la diferencia aparece en 8 de los 9 puestos.
2. **Las salidas se concentran en los primeros años.** Con hasta 2 años de antigüedad se va el 29,8% (34,9% en el primer año), y esas personas aportan el 43% de las salidas. Desde los 3 años, la proporción baja a 14% o menos.
3. **El nivel 1 concentra 6 de cada 10 salidas.** Son 543 personas (37% de la plantilla) y se fue el 26,3%.
4. **El primer año con un gerente nuevo es crítico.** Entre quienes llevan menos de un año con su gerente actual se fue el 32,3%, contra 12,6% del resto.
5. **Sin stock options y con viajes frecuentes, más salidas.** Sin stock options se fue el 24,4% (contra 9,9%); con viajes frecuentes, el 24,9% (contra 14,1%).
6. **Cobrar menos que el resto del propio nivel pesa más que el sueldo en sí.** Dentro de un mismo nivel, la diferencia de sueldo entre quienes se fueron y quienes siguen casi desaparece. Lo que se asocia con la salida es cobrar menos de 0,95 veces la mediana del propio nivel: 19,7% de salidas, contra 13,8% del resto.
7. **La satisfacción importa, pero menos de lo que se supone.** Con puntajes bajos de satisfacción se fue entre el 19,6% y el 20,1%, contra 13,6% a 14,7% con puntajes altos. Es un indicador de contexto, no la palanca principal.
8. **El riesgo se puede ordenar.** Con 6 puntos o más en el puntaje de riesgo se fue el 44,6%. El cruce más crítico es nivel 1 con horas extra: 156 personas, de las cuales se fue el 52,6%.

![Horas extra](dashboard/02-horas-extra.png)

![Antigüedad](dashboard/03-antiguedad.png)

## Propuestas

Ordenadas por impacto esperado. Como referencia, cada 10 salidas evitadas ahorran entre 287.000 y 574.000.

1. **Ordenar las horas extra y los viajes frecuentes:** revisar la carga en los puestos más expuestos, redistribuir tareas y fijar un tope con seguimiento mensual.
2. **Acompañar los primeros dos años:** tutor asignado, seguimiento a los 3, 6 y 12 meses y un plan de crecimiento visible.
3. **Armar un protocolo de cambio de gerente:** conversación de transición y seguimiento durante el primer año del nuevo vínculo.
4. **Revisar la política de stock options:** piloto en los niveles 1 y 2, con medición antes de generalizarlo.
5. **Corregir los sueldos por debajo de la mediana del nivel:** priorizar a las 584 personas que cobran menos de 0,95 veces la mediana de su nivel.
6. **Usar el puntaje de riesgo como alerta temprana:** revisión trimestral de RR. HH. de las 158 personas que siguen en la empresa con 6 puntos o más.

![Puntaje de riesgo](dashboard/04-puntaje-riesgo.png)

## Metodología

- **Proporción, no tasa de rotación.** Los datos son un único corte en el tiempo, sin fechas de ingreso ni de egreso. Por eso el indicador es la proporción de salidas registradas sobre los empleados analizados: una tasa de rotación necesitaría un período definido.
- **Comparación contra la línea base.** Para cada grupo se calcula su proporción de salidas y cuántas veces supera (o queda por debajo de) el 16,1% general.
- **Puntaje de riesgo de 0 a 11.** Suma puntos por siete factores: horas extra (el de más peso, 3 puntos), sin stock options, nivel 1, viajes frecuentes, hasta 2 años de antigüedad, ingreso bajo para su nivel y primer año con el gerente actual. Los pesos de cada factor se basan en una regresión logística.
- **Regla de muestra chica.** Los grupos de menos de 30 personas o con menos de 10 salidas se marcan como muestra chica y no se usan para decidir.
- **Costo de reemplazo.** Supuesto de trabajo: reemplazar a una persona cuesta entre la mitad y la totalidad de su salario anual. Debe validarse con Finanzas.

## Límites del análisis

- Los datos muestran asociaciones, no causas. La regresión logística tampoco prueba causas: se usó para ponderar los factores del puntaje.
- Varios factores describen a las mismas personas, por eso sus porcentajes no se suman entre sí.
- El puntaje de riesgo y la regresión se armaron con los mismos datos: hay que validarlos con las salidas de un próximo período antes de usarlos para decidir.
- La base no incluye costos ni moneda: el costo estimado es un supuesto de trabajo.

## Datos

| | |
|---|---|
| **Fuente** | IBM HR Analytics Employee Attrition & Performance, publicado en Kaggle |
| **Empresa** | Base creada por científicos de datos de IBM; no corresponde a una empresa real |
| **País** | Estados Unidos (origen de la publicación) |
| **Tipo de datos** | Sintéticos |
| **Volumen** | 1.470 empleados, 35 variables |
| **Alcance** | Un único corte en el tiempo, sin fechas de ingreso ni de egreso |
| **Contexto** | Proyecto integrador de consigna libre del Programa Ejecutivo de Data Analytics de Gastón Martos. Las preguntas de negocio, las métricas, el puntaje de riesgo y los criterios de análisis son de elaboración propia. |

## Estructura del repositorio

```
analisis-rotacion-personal
├── README.md
├── data
│   ├── hr-employee-attrition-original.csv     # datos tal como se recibieron
│   └── hr-employee-attrition-procesado.csv    # datos con las columnas auxiliares
├── dashboard
│   ├── 01-reporte-general.png
│   ├── 02-horas-extra.png
│   ├── 03-antiguedad.png
│   └── 04-puntaje-riesgo.png
└── docs
    ├── analisis-rotacion-personal.pdf            # análisis completo
    └── hr-employee-attrition-resumen-ejecutivo.pdf  # resumen ejecutivo
```

## Herramientas

**Google Sheets**

| Fórmula | Para qué se usó |
|---|---|
| **SI** | Armar los tramos y categorías de las columnas auxiliares (antigüedad, edad, satisfacción, etc.), la marca de salida (1/0), el tramo de puntaje y el aviso de tamaño de muestra. |
| **O** | Dentro de SI, para marcar "Muestra chica" cuando un grupo tiene menos de 30 personas o menos de 10 salidas. |
| **BUSCARV** | Traer los puntos de cada factor desde la hoja de puntaje para calcular el puntaje de riesgo de cada persona. |
| **CONTAR.SI** | Contar empleados por categoría o tramo en las tablas del reporte tabular. |
| **CONTAR.SI.CONJUNTO** | Contar con dos condiciones a la vez, por ejemplo salidas por tramo, o personas con 6 puntos o más que siguen en la empresa. |
| **SUMA** | Totales de las tablas y puntaje máximo posible. |
| **MEDIANA** con **FILTER** | Calcular la mediana de ingreso de cada nivel, quedándose solo con los ingresos del mismo nivel. |

Otras herramientas:
- **Tablas dinámicas** con promedio, suma, cuenta y mediana.
- **Formato condicional** con fórmula personalizada, para colorear el puntaje de riesgo.
- **XLMiner Analysis ToolPak** (complemento de Google Sheets), para la regresión logística que pondera los factores del puntaje.
- **Gráficos** armados a partir de las tablas.

## Autora

**Micaela Perrone** · Data & BI Analyst
[LinkedIn](https://www.linkedin.com/in/micaela-perrone)
