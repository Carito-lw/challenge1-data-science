# 🚀 Quick Start - Data Analytics Platform

## Ejecución Rápida

```bash
cd /workspace/data_analytics_app
./run.sh
```

O manualmente:

```bash
streamlit run app.py --server.address 0.0.0.0 --server.port 8501
```

## Acceso

Una vez iniciado, accede a la aplicación en:
- **Local**: http://localhost:8501
- **Red**: http://[tu-ip]:8501

## Características Principales

### 6 Pestañas Funcionales:

1. **📋 Overview** - Vista general del dataset
2. **🔍 Preliminary Analysis** - Análisis estadístico preliminar
3. **📈 Interactive Dashboard** - Visualizaciones interactivas
4. **🤖 Predictions & ML** - Modelos predictivos
5. **💡 Insights & Reports** - Insights automáticos y reportes
6. **💻 Code Export** - Generación de código Python

## Formatos Soportados

- ✅ CSV (.csv)
- ✅ Excel (.xlsx, .xls)
- ✅ JSON (.json)
- ✅ Parquet (.parquet)

## Prueba con Datos de Muestra

Si no tienes datos a mano, usa el botón **"📦 Try with Sample Data"** en la pantalla de bienvenida.

## Estructura de Archivos

```
/workspace/data_analytics_app/
├── app.py              # Aplicación principal
├── run.sh             # Script de inicio
├── requirements.txt   # Dependencias
├── README.md          # Documentación completa
└── .streamlit/
    └── config.toml    # Configuración
```

## Funcionalidades por Rol

### Analista de Datos
- Exploración rápida de datos
- Estadísticas descriptivas
- Visualizaciones interactivas
- Reportes automáticos

### Científico de Datos
- Regresión Lineal y Random Forest
- Clasificación Logística
- Métricas de rendimiento
- Importancia de features

### Ingeniero de Datos
- Validación de calidad
- Detección de valores faltantes
- Generación de código
- Exportación de pipelines

¡Disfruta de la plataforma! 📊
