# Econometría financiera: Bitcoin y tasa objetivo de Banxico

Proyecto académico colaborativo de Econometría II (2026). Estudio de series de tiempo mensuales, rendimientos y política monetaria en el periodo 2020–2025, con diciembre de 2019 como base para el primer rendimiento.

## Metodología

- Preparación de cierres mensuales BTC/USD y tasa objetivo de Banco de México.
- Pruebas ADF, KPSS y Zivot-Andrews; correlogramas ACF/PACF.
- Comparación AR y ARIMA, selección AIC/BIC y diagnósticos residuales.
- Cointegración, ARDL, pruebas exploratorias de Granger y evaluación de efectos ARCH.
- Pronósticos históricos condicionados y discusión de limitaciones.

## Hallazgos reportados

La correlación contemporánea entre el rendimiento mensual y el cambio de tasa fue débil y negativa (r = −0.184, p = 0.124). Las especificaciones dinámicas evaluadas no aportaron evidencia estadísticamente significativa de una relación al 5%. ARIMA(0,1,0) sin deriva fue seleccionado para el logaritmo del precio, y ARDL(0,0) obtuvo los menores AIC/BIC en la segunda parte.

La muestra completa se utilizó para estimar los modelos; los errores dentro de muestra no prueban capacidad predictiva fuera de muestra. Los pronósticos de enero a junio de 2026 se construyeron desde diciembre de 2025. El análisis es académico, no una recomendación de inversión.

## Cómo reproducir

1. `python -m pip install -r requirements.txt`
2. Obtener de forma legítima los datos históricos de Investing.com (BTC/USD, cierres mensuales desde diciembre de 2019) y Banco de México SIE, serie SF61745 (tasa objetivo). Colocar junto al cuaderno los archivos de exportación con nombres `2020-2026 Bitcoin USD(1).csv` (o sin el sufijo) y `2020-2026 T. Objetivo Banxico.csv`. Consultar el bloque de lectura si las columnas del archivo actual difieren del exportado originalmente.
3. Ejecutar `bitcoin_banxico.ipynb` en Jupyter, en orden.

## Créditos y alcance

Proyecto grupal, compartido con autorización del equipo. Versión de portafolio con salidas guardadas y metadatos de sesión retirados; se preservan el código y las interpretaciones. Los datos de terceros no se redistribuyen. Los resultados son los del trabajo original; esta versión no se ha reejecutado de extremo a extremo.
