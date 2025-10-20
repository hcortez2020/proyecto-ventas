## Estructura del proyecto

proyecto/
│
├── procesar.py          # Script principal
├── test.py     # Pruebas unitarias con pytest
├── ventas.csv                  # Archivo de entrada (ejemplo)
└── README.md                   # Este archivo

## Requisitos

Instalar **Python 3.8+** y el gestor de paquetes `pip`.

Instalar las dependencias necesarias:

```bash
pip install pandas pytest
```

## Ejecución del script principal

Para procesar el archivo `ventas.csv`:

```bash
python procesar.py
```

Genera un nuevo archivo llamado `ventas_limpias.csv` con las filas limpias y la columna `Total`.


## Ejecución de test

Para ejecutar las pruebas unitarias:

```bash
pytest -v
```

Ejecutará automáticamente el archivo `test.py` y mostrará los resultados de la prueba.

Ejemplo de salida esperada:

```
============================= test session starts =============================
collected 1 item

test.py::test_calcular_total PASSED                      [100%]

============================== 1 passed in 0.03s =============================
```
## Descripción de las funciones

| Función | Descripción |
|----------|--------------|
| `limpiar_datos(df)` | Elimina filas con valores nulos o con `Cantidad` negativa. |
| `calcular_total(df)` | Crea la columna `Total = Cantidad * Precio_Unitario`. |
| `procesar_archivo(ruta_csv, salida_csv)` | Lee, limpia, calcula el total y guarda el resultado en un nuevo CSV. |
