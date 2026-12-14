# Air Quality — Proyecto de análisis de datos

Este repositorio contiene el análisis exploratorio del dataset **AirQualityUCI**.

## Empieza aquí

Abre el informe integrado:

**[`docs/INFORME_AIR_QUALITY.md`](docs/INFORME_AIR_QUALITY.md)**

El informe reúne en un solo recorrido el objetivo, el dataset y diccionario de variables, la preparación de datos, los gráficos, los resultados, las conclusiones y el registro de decisiones del equipo.

## Estructura del proyecto

```text
AirQuality_VSCode_Proyecto/
├── data/                 # Archivos originales CSV y Excel
├── docs/
│   └── INFORME_AIR_QUALITY.md
├── outputs/
│   ├── figures/          # Gráficos PNG usados en el informe
│   └── *.csv             # Tablas y resultados calculados
├── src/
│   └── analisis_air_quality.py
├── requirements.txt
└── README.md
```

## Ejecutar el análisis

Abre esta carpeta en VS Code y ejecuta en el terminal:

```powershell
py -m pip install -r requirements.txt
py src/analisis_air_quality.py
```

Los gráficos se guardan en `outputs/figures/`. Para verlos dentro de VS Code, abre `docs/INFORME_AIR_QUALITY.md` y utiliza **Open Preview** (`Ctrl+Shift+V`). Las imágenes están enlazadas dentro de sus apartados correspondientes.

## Nota

Los archivos originales de `data/` deben conservarse sin modificaciones. El tratamiento del código `-200` se aplica a una copia de análisis, según se explica en el informe.
