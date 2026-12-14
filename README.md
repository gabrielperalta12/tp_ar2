# Desafío final de Aprendizaje por Refuerzo II

**Autor:** Victor Gabriel Peralta.

Reposición de inventario con dos configuraciones PPO, tres semillas de entrenamiento y comparación con el óptimo del modelo por programación dinámica. Los parámetros del comercio son sintéticos. El notebook incluye todo el código; no necesita scripts auxiliares ni archivos de datos externos.

## Ejecutar con uv

Requisito: tener `uv` instalado. Desde la raíz de este repositorio:

```bash
uv sync --locked
uv run jupyter lab desafio_inventario.ipynb
```

Seleccionar **Python 3 (ipykernel)** y ejecutar todas las celdas. `uv` crea y utiliza `.venv/` dentro de este proyecto; no requiere el proyecto `ar2` ni activar el entorno manualmente. `uv.lock` fija las versiones resueltas y `.python-version` selecciona Python 3.12.

Alternativamente, ejecutar todo desde terminal, guardando las salidas en otra copia del notebook:

```bash
uv run jupyter nbconvert --to notebook --execute desafio_inventario.ipynb --output desafio_inventario_ejecutado.ipynb --ExecutePreprocessor.timeout=600
```

Ejecutar estos comandos desde la carpeta del repositorio para mantener los resultados allí. No ejecutar simultáneamente dos entrenamientos sobre la misma carpeta de resultados.

## Archivos

- `desafio_inventario.ipynb`: notebook autocontenido.
- `informe_desafio_final.pdf`: informe con resultados, curvas, código relevante y limitaciones.
- `pyproject.toml`, `uv.lock`, `.python-version`: entorno reproducible.
- `.gitignore`: excluye el entorno y archivos temporales del repositorio.

Al ejecutar se generan `modelos/`, `resultados/`, `figuras/`, el PDF actualizado y `entrega_desafio.zip`. Las ejecuciones terminadas se recuperan de caché cuando coinciden configuración y versiones; en una clonación sin modelos, se entrena de nuevo. No hace falta subir `.venv/`. Los archivos `resolver_desafio.py`, `empaquetar_entrega.py` y `VALIDACION.txt` no son necesarios para ejecutar este notebook.

El ZIP generado desde el notebook toma la versión del `.ipynb` que esté guardada en disco en ese momento; guardar el notebook después de ejecutar para conservar sus salidas. El repositorio puede publicarse sin usar ese ZIP.

## Resultados y alcance

En la ejecución verificada para esta versión, los seis entrenamientos sumaron aproximadamente 16,2 segundos en CPU con un hilo; no incluye instalación, test final ni generación del PDF y no garantiza el tiempo en otra máquina. Se conservan las tres semillas y las 65 536 transiciones por entrenamiento.

PPO A obtuvo una brecha media de 2,26% respecto del óptimo; PPO B, 3,48%. El óptimo exacto corresponde a Bellman para el modelo finito, no a PPO. La mejora de A sobre la regla simple es pequeña y B no la supera. No se afirma validación empresarial ni superioridad general fuera de estas condiciones.

## Repositorio y evidencia

Código público: [https://github.com/gabrielperalta12/tp_ar2](https://github.com/gabrielperalta12/tp_ar2). El notebook y el informe incluyen este enlace.

La ejecución exporta `resultados/comparacion.csv`, `resultados/por_semilla.csv`, `resultados/evidencia.json`, las trayectorias comunes del test y las tablas de decisiones. El informe incluye resultados por semilla y distingue beneficio, servicio y brecha respecto de Bellman.

`DESAFIO_REPO_URL` permite cambiar el enlace al reutilizar el proyecto. Para ejecutar una comprobación corta, definir `DESAFIO_PERFIL=prueba`; esos resultados se guardan por separado y no sustituyen la evaluación completa.

## Google Colab

Se puede subir únicamente el notebook y ejecutar todo. Su primera celda instala las dependencias necesarias. No requiere GPU. La ruta Colab está preparada, pero las verificaciones de esta entrega se realizaron localmente.
