# Data Portfolio – Supply Chain & Tennis

Bienvenido/a a tu portafolio de datos. Este repositorio está pensado para mostrar habilidades en **Excel/Power Query, SQL, Python, Power BI/Tableau y ML**, aplicadas a **cadena de suministro** y **tenis**.

## 🚀 Objetivos
- Construir proyectos reales con datasets públicos o internos (cuando sea posible).
- Documentar hallazgos y decisiones como si fueran casos de negocio.
- Demostrar automatización y uso de IA para análisis/reportes.

## 🧭 Estructura
```
/supply_chain      -> Proyectos de cadena de suministro
/tenis             -> Proyectos de análisis de tenis
/machine_learning  -> Modelos, experimentos y comparativas
/dashboards        -> Archivos de Power BI/Tableau e imágenes exportadas
/notebooks         -> Notebooks de análisis (Jupyter)
/scripts           -> Scripts utilitarios (Python, SQL, etc.)
/data/raw          -> Datos originales (no versionados en git)
/data/processed    -> Datos procesados o muestras
/docs              -> Documentación, reportes y gráficos exportados
```
> ⚠️ `data/raw` está ignorado por Git para evitar subir datos pesados/sensibles. Usa `data/processed` para muestras pequeñas.

## 🛠️ Stack principal
- **Excel + Power Query**
- **SQL** (PostgreSQL/MySQL/SQL Server)
- **Python** (pandas, numpy, matplotlib/seaborn, scikit-learn)
- **Power BI / Tableau**
- **Git & GitHub**
- **IA aplicada** (ChatGPT API para reportes/automatizaciones)

## 📚 Proyectos destacados
### Supply Chain
- **OTD Dashboard** – KPIs de On-Time Delivery con segmentación por proveedor/parte.
- **Lead Time Predictor** – Modelo de regresión para predecir retrasos.

### Tenis
- **Player Performance Explorer** – Visual de rendimiento por superficie/rivalidad.
- **Match Outcome Predictor** – Probabilidad de victoria por torneo.

## ▶️ Cómo ejecutar
1. Crea y activa un entorno:
   ```bash
   python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Coloca datasets en `data/raw/` (o configura rutas en los notebooks).
3. Ejecuta notebooks en `notebooks/` o scripts en `scripts/`.

## 🔗 Dashboards
Exporta imágenes de Power BI/Tableau a `dashboards/exports` y enlaza aquí capturas + enlaces públicos.

## 🧪 IA y automatización
Guarda scripts que generen **resúmenes automáticos**, **reportes periódicos** o **explicaciones en lenguaje natural** en `scripts/ai/`.

## 🗺️ Roadmap (ejemplo)
- [ ] Publicar primer dashboard de OTD (Power BI)
- [ ] Subir notebook de análisis de jugador ATP/WTA
- [ ] Entrenar modelo básico de predicción de retrasos
- [ ] Automatizar reporte semanal con IA

## 👤 Autor
- Nombre: TU NOMBRE
- LinkedIn: TU PERFIL
- Contacto: TU EMAIL
