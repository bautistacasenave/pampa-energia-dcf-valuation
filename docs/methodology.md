# Metodología

Transcripción del anexo metodológico del informe (`report/pampa-energia-dcf-report.pdf`, páginas 8 y 9).

**Pampa Energía (PAM)** · Valuación al 30/06/2026 · Datos de mercado al 30/10/2026 · USD nominales

## Free Cash Flow to the Firm (FCFF)

`FCFF = EBIT × (1 − t) + D&A − CAPEX − inversión en WK`

**Horizonte.** Primer período 2S26E (2026E menos el 1S26 real) y años completos 2027E a 2030E; flujos a fin de período, con tiempos de 0,5; 1,5; 2,5; 3,5 y 4,5 años.

**EBITDA.** Ventas − OPEX, sin deterioros ni asociadas, que se valúan en el puente.

**CAPEX.** Se usa CAPEX bruto, medido como las altas de propiedad, planta y equipo por segmento en base devengado. Las depreciaciones se suman por separado.

**Inversión en working capital.** Se mide el capital de trabajo operativo, con componentes del activo y del pasivo corriente. Se proyecta como el 20 % de las ventas anuales, como saldo de cierre de cada año.

**Proyecto urea.** Quedan excluidos del caso base, tanto el capex como los ingresos. Sus beneficios empiezan hacia 2030.

## Puente de valor empresa a patrimonio

`Patrimonio = EV − deuda neta + asociadas − participaciones no controlantes`

`Valor por ADR = (Patrimonio ÷ acciones en circulación) × acciones por ADR`

- Las inversiones en negocios conjuntos y asociadas quedan fuera del flujo: las participaciones cotizantes (TGS y Transener) se toman a valor de mercado y el resto a valor contable.
- Las participaciones no controlantes se valúan a valor contable.
- La deuda neta se valúa con la definición propia de la empresa, que excluye derivados y activos financieros no corrientes.
- El EV de mercado de las comparables se construye con la misma definición en sentido inverso.

## WACC

`WACC = (wa × ka) + (we × ke)`

### Costo del capital

Se utilizó el modelo CAPM con riesgo país aditivo:

`ke = rf + β × (rm − rf) + riesgo país`

- La tasa libre de riesgo es el rendimiento del bono del Tesoro de Estados Unidos a 10 años al 30/10/2026.
- El riesgo país es el spread soberano argentino al 30/10/2026.
- Para el equity risk premium se usó la diferencia entre el promedio geométrico del retorno del S&P 500 y el bono a 10 años, con la serie completa 1928–2025.
- El beta desapalancado se estimó como promedio de los sectores Power y Oil/Gas en mercados emergentes (Damodaran).

`βL = βU × [1 + (1 − t) × (P/PN)]`

Para el costo de capital de terceros (ka) se utilizó la TIR de la ON (MGCRD) con vencimiento en 2037 al 30/10/2026.

## Valor terminal

`VT = FCFF terminal normalizado ÷ (WACC − g)`

Crecimiento a perpetuidad (Gordon) con g = 2,0 % en dólares y año terminal normalizado. Se descuenta con el factor del último período (4,5 años).

## Escenarios

Varían el crecimiento de ventas, el margen EBITDA y el factor de capex. Se mantienen iguales las depreciaciones sobre ventas, la tasa de impuesto, el capital de trabajo sobre ventas y la relación capex/depreciaciones. El WACC y g se sensibilizan aparte, en una grilla WACC × g.

## Reverse DCF

Con los flujos del caso base y g constantes, se busca el WACC que iguala el valor por ADR al precio de mercado. De ese WACC se despeja el ke implícito, con la misma ka y las mismas ponderaciones. El valor por acción se convierte a pesos con el dólar CCL para compararlo con el precio local.

## Comparables

Se usan cuatro empresas locales listadas (YPF, Vista, Central Puerto y TGS) como referencia de contraste del DCF, no como un método de valuación independiente. Los múltiplos se calculan a los últimos doce meses.

- El EV se arma con la misma definición que el puente del DCF.
- Se usa el EBITDA informado por cada empresa o se calcula con la misma definición que Pampa, según disponibilidad de los datos.
- El P/E usa el resultado atribuible a los accionistas de la controlante o el total, según disponibilidad de los datos.

## Fuentes

- Century Tested. (2026, 6 de octubre). Stock, bond and inflation returns by year, 1928–2025.
- Damodaran, A. (2026). Data Sets. Stern School of Business, New York University.
- Pampa Energía S.A. (2026). Estados financieros y Financial tables (4T23, 4T24, 4T25 y 2T26).
- Rava Bursátil. (2026, 30 de octubre). Riesgo país y dólar CCL.
- U.S. Department of the Treasury. (2026, 30 de octubre). Daily Treasury Par Yield Curve Rates.
- Yahoo Finance. (2026, 30 de octubre). Cotizaciones de acciones y ADR.
- YPF, Vista, Central Puerto y TGS. (2026). Estados financieros y presentaciones de resultados al 30 de junio de 2026.

---

*Material de investigación cuantitativa; no constituye una recomendación de inversión.*