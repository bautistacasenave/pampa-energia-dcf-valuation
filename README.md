# Pampa Energía: ¿qué descuenta el mercado?

Valuación de Pampa Energía por flujo de fondos descontado (DCF), contrastada con múltiplos de empresas comparables.

## La pregunta

¿Qué hay que creer para justificar el precio de mercado de Pampa Energía? En lugar de preguntar cuánto podría valer en el mejor de los casos, el análisis estima el valor por DCF y calcula qué tasa de descuento haría falta para llegar al precio actual (reverse DCF).

## Resultado principal

Con los supuestos del modelo, el valor por ADR queda por debajo del precio de mercado (US$72,65) en los tres escenarios operativos, desde US$31,45 en el bajista hasta US$66,02 en el alcista, con US$48,83 en el caso base. Según el informe, lo que cierra la diferencia es la tasa de descuento y no los flujos.

Valuación al 30/06/2026. Datos de mercado al 30/10/2026. USD nominales.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| [`report/pampa-energia-dcf-report.pdf`](report/pampa-energia-dcf-report.pdf) | Informe completo |
| [`model/pampa-energia-dcf-model.xlsx`](model/pampa-energia-dcf-model.xlsx) | Modelo en Excel (se descarga para abrirlo) |
| [`docs/methodology.md`](docs/methodology.md) | Metodología y fuentes de datos |

## Metodología (resumen)

- Flujo de caja libre a la firma (FCFF) proyectado hasta 2030E, con valor terminal por crecimiento a perpetuidad (g = 2,0 %).
- Tasa de descuento: WACC, con costo del capital propio por CAPM más riesgo país aditivo.
- Tres escenarios (bajista, base y alcista) que varían el crecimiento de ventas, el margen EBITDA y el factor de capex. El WACC y g se sensibilizan aparte, en una grilla.
- Comparables: YPF, Vista, Central Puerto y TGS, como contraste del DCF y no como método de valuación independiente.
- El proyecto de urea queda fuera del caso base.

El detalle completo está en [`docs/methodology.md`](docs/methodology.md).

## Fuentes de datos

Estados financieros de las empresas, Damodaran (Stern School of Business, NYU), Century Tested (retornos históricos 1928–2025), Departamento del Tesoro de EE. UU., Rava Bursátil y Yahoo Finance. El detalle con fechas está en `docs/methodology.md`. Los datos de terceros pertenecen a sus respectivas fuentes.

## Autor

Bautista Cardoso Casenave. Estudiante de Economía (UBA) | Idóneo CNV.

© 2026 Bautista Cardoso Casenave. Todos los derechos reservados.

---

*Material de investigación cuantitativa. No constituye una recomendación de inversión (NFA).*