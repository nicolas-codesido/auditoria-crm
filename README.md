# Auditoría de calidad de un CRM

Caso práctico: Marketing va a repartir el presupuesto de 2027 con el histórico de Salesforce. ¿Son fiables los datos?

![Euros vendidos por cada euro gastado en cada tipo de campaña](docs/roi.png)

- Con los datos tal cual, ganan los webinars. Corregidos, los eventos venden más por euro: **1,30 € frente a 1,12 €**. La ventaja no es segura.
- **4 importes** que parecen errores multiplican por 9 la previsión de ventas (11,9 millones frente a 1,3).
- **242 personas** siguieron recibiendo email después de darse de baja.

**Herramientas:** Python (pandas, Matplotlib).

Datos ficticios: 48 campañas, 4.160 contactos, 15.300 envíos y 1.600 oportunidades de venta.

## Archivos

| Archivo | Qué es |
|---|---|
| [`Informe_auditoria_CRM.pdf`](docs/Informe_auditoria_CRM.pdf) | Conclusiones para quien decide |
| [`auditoria.ipynb`](notebooks/auditoria.ipynb) | 54 reglas de calidad, índice, correcciones y cálculos |
| [`extraccion_salesforce_campanas.xlsx`](data/extraccion_salesforce_campanas.xlsx) | Datos de partida |

Instala las dependencias con `python -m pip install -r requirements.txt` desde la raíz del proyecto y ejecuta el notebook desde `notebooks/`.
