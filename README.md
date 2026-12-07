# RappiPlus: de datos a decisiones de negocio

Análisis de punta a punta del servicio de suscripción **RappiPlus** (enero a junio de 2025): calidad de datos, rentabilidad, funnel de conversión, retención por cohortes, un test A/B en el checkout y un dashboard ejecutivo en Tableau Public.

**[Ver el dashboard en Tableau Public](https://public.tableau.com/app/profile/camilo.andres.medina.mendez/viz/RappiPlusDedatosadecisiones/OverviewEjecutivo)**

![Overview ejecutivo del dashboard](images/dashboard_overview.png)

## Contexto

RappiPlus es una suscripción pensada para que los usuarios compren con más frecuencia y generen más valor. El equipo de negocio no tenía claro si el servicio cumplía ese objetivo. El análisis responde seis preguntas, cada una apoyada en la anterior:

| Paso | Pregunta de negocio | Herramienta | Resultado |
|---|---|---|---|
| 1 | ¿Podemos confiar en los datos? | Python (pandas) | Datasets limpios |
| 2 | ¿El negocio es rentable? | Python | KPIs de revenue, costo y profit |
| 3 | ¿Dónde se pierden los usuarios? | SQL (PostgreSQL) | Funnel de conversión |
| 4 | ¿Los usuarios regresan? | SQL | Retención por cohortes |
| 5 | ¿El cambio en el checkout funciona? | Python (scipy) | Test z de dos proporciones |
| 6 | ¿Cómo lo comunicamos? | Tableau Public | Dashboard ejecutivo y de detalle |

## Hallazgos principales

**1. Los datos eran confiables tras una limpieza puntual, pero 10 pedidos distorsionaban todo.**
Se eliminaron 194 de 25.100 pedidos (0,77 %): duplicados, registros incompletos y cantidades imposibles. Diez pedidos con 10.000 o 20.000 unidades sumaban 42,3 millones de revenue, más de cuatro veces el revenue real del semestre.

**2. El negocio es rentable, pero el marketing se lleva la mitad del margen.**

| KPI | Valor |
|---|---|
| Revenue | 9.610.019 |
| Profit bruto | 5.781.150 (margen 60,2 %) |
| Gasto en marketing | 2.871.844 |
| Profit neto | 2.909.306 (margen 30,3 %) |
| Ticket promedio | 385,85 |
| Productos por orden | 1,50 |

**3. Un producto pierde dinero y el 18 % de las órdenes se vende bajo costo.**
Laptop-Gaming-16GB tiene profit negativo (−93.622): el 54 % de sus órdenes se vende por debajo del costo. En total, 4.528 órdenes (18,2 %) tienen profit negativo, concentradas en Laptop, Jacket-Winter-M y Blender-XL-Red. El margen no cambia por país, dispositivo ni categoría: depende del producto.

**4. El funnel convierte bien, pero el pago es el punto débil.**
El 80,04 % de los usuarios que llegan a la plataforma termina comprando. El mayor abandono está entre `begin_checkout` y `add_payment_info`: se pierde el 13,29 % (958 usuarios), justo cuando ya decidieron comprar.

**5. Solo 4 de cada 10 usuarios vuelven, pero los que vuelven se quedan.**
La retención es de 42,0 % en la semana 1 y 41,9 % en la semana 3: la curva es plana. La pérdida ocurre en la primera semana tras el registro.

**6. La nueva UI del checkout no demostró mejorar la conversión.**
Control 15,69 % frente a tratamiento 16,29 % (+0,60 puntos), con p-value de 0,416: no se rechaza la hipótesis nula. Con unos 5.000 usuarios por grupo, el test solo podía detectar diferencias de unos 2 puntos; confirmar una mejora de 0,6 puntos exigiría unos 59.000 usuarios por grupo.

## Recomendaciones

- **Precio mínimo por producto** por encima del costo, empezando por Laptop-Gaming-16GB, Jacket-Winter-M y Blender-XL-Red.
- **Revisar el gasto en marketing:** el canal `organic` registra casi un millón de gasto; `paid_search` es el canal más eficiente (3,48 de revenue por cada unidad invertida).
- **Reforzar la activación en la primera semana** tras el registro (onboarding, incentivo al primer pedido), donde se pierde la mayoría de los usuarios.
- **Mejorar el paso de pago:** guardar medios de pago, ofrecer pagos rápidos y revisar errores de validación de tarjeta.
- **No implementar la nueva UI del checkout** con la evidencia actual; ampliar el experimento o probar un cambio de mayor alcance en el paso de pago.

## Dashboard

Construido en Tableau Public con los CSV limpios de `data/clean/`:

- **Overview Ejecutivo:** KPIs, órdenes con pérdida, costo frente a profit por mes, profit por producto, revenue acumulado (YTD) y variación frente al mes anterior.
- **Detalle:** unidades por producto y tabla de órdenes con su profit, con drill-through desde el Overview.

- Filtros comunes de fecha, categoría y país.

![Vista de detalle del dashboard](images/dashboard_detalle.png)


Los pedidos se relacionan con el catálogo por producto y con un calendario (`dim_fecha.csv`) por fecha. Marketing se conecta como fuente separada para no duplicar el gasto en cada pedido.

## Estructura del repositorio

```
rappiplus-datos-a-decisiones/
├── notebooks/
│   └── rappiplus_analisis.ipynb   # Análisis completo, pasos 1 a 6
├── data/
│   └── clean/                     # Datos limpios que usa el dashboard
│       ├── orders_clean.csv
│       ├── catalog_clean.csv
│       ├── marketing_clean.csv
│       └── dim_fecha.csv
├── images/
│   ├── dashboard_overview.png
│   └── dashboard_detalle.png
├── requirements.txt
├── .env.example                   # Variables para la conexión a la base de datos
└── README.md
```

## Cómo reproducirlo

```bash
pip install -r requirements.txt
jupyter notebook notebooks/rappiplus_analisis.ipynb
```

- Los pasos 1, 2 y 5 leen los datos originales desde las URL públicas del curso.
- Los pasos 3 y 4 consultan una base de datos PostgreSQL del curso. Copia `.env.example` como `.env` y rellena las credenciales; el archivo `.env` no se sube al repositorio.

## Herramientas

Python (pandas, NumPy, SciPy, SQLAlchemy) · SQL (PostgreSQL: CTE y funciones de ventana) · Tableau Public · Jupyter

## Autor

**Camilo Andrés Medina Méndez** · Proyecto final del bootcamp de Data Analytics de TripleTen.

---

### English summary

End-to-end analysis of **RappiPlus**, a subscription service within the Rappi delivery app (January–June 2025): data cleaning, profitability KPIs, conversion funnel (SQL), cohort retention (SQL), a checkout A/B test and an executive dashboard in Tableau Public. Key findings: the business is profitable (60.2% gross margin, 30.3% net of marketing), but 18.2% of orders are sold below cost, driven by three products; 80% of visitors end up purchasing, with the largest drop at the payment step (13.3%); retention stays flat at about 42% after the first week, so the main loss happens at activation; and the new checkout UI showed no significant effect on conversion (p = 0.42).
