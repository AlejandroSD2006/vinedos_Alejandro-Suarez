# Informe de la práctica UD3 · Calidad del suelo en viñedos

> ✏️ **Plantilla.** Complétala y guárdala como `docs/informe.md`; el PDF final se genera a partir de ella (ver `guias/guia_informe_pdf.md`). Sustituye los textos entre `[corchetes]`. Las capturas van en `docs/capturas/` y se enlazan así: `![A1 · Entorno de Colab](capturas/A1_entorno_colab.png)`. **Comenta con tus palabras**: una tabla o una captura sin explicación no cuenta.
> ⚠️ Evita emojis y símbolos raros si vas a usar el script `md_a_pdf.py`.

**Autor:** `[Nombre y apellidos]` · **Repositorio:** `[URL]` · **Versión final:** `[v0.2.0]` · **Fecha:** `[dd/mm/aaaa]`

## 1. Entorno de ejecución

| Dato | venv + pip | uv |
|---|---|---|
| Sistema operativo | Linux 7.3.8 | Linux 7.3.8 |
| Versión de Python | 3.14.10 | 3.12.16 |
| pandas · numpy · scikit-learn | 3.1.2 · 2.5.5 · 1.9.1 | 3.1.2 · 2.5.5 · 1.9.1 |
| matplotlib · seaborn · pillow | 3.11.2 · 0.13.2 · 13.0.0 | 3.11.2 · 0.13.2 · 13.0.0 |
| pytest · pytest-cov · pytest-bdd | 9.2.0 · 7.1.0 · 9.0.1 | 9.2.0 · 7.1.0 · 9.0.1 |

Versiones del cuaderno de la Parte A: pandas 2.3.3, numpy 2.5.3 y scikit-learn 1.9.1. Las del proyecto son distintas en pandas y numpy. Importa que coincidan porque una versión nueva puede cambiar un resultado o romper el código. Por eso guardo las versiones exactas.

## 2. Parte A · Prototipo del cuaderno

Ejecuté el cuaderno en mi ordenador con Visual Studio Code en lugar de Colab. Uso 2000 registros y semilla 42. El cuaderno ejecutado está en `notebooks/01_prototipo_colab.ipynb`.

| Modelo | MAE | RMSE | R² |
|---|---|---|---|
| Media (referencia) | 5,778 | 6,842 | -0,007 |
| Ridge | 5,425 | 6,347 | 0,133 |
| Bosque aleatorio | 2,240 | 2,806 | 0,831 |

| Entorno | Núcleos | GPU | `n_jobs=1` (s) | `n_jobs=-1` (s) |
|---|---|---|---|---|
| Local · CPU | 16 | no | 1,51 | 0,44 |
| Colab · GPU | sin probar | sin probar | sin probar | sin probar |

Versiones usadas en el cuaderno: Python 3.12.16, numpy 2.5.3, pandas 2.3.3, matplotlib 3.11.2, seaborn 0.13.2 y scikit-learn 1.9.1. Importa que coincidan con las de otro ordenador porque una versión distinta puede cambiar resultados o romper el código.

![A1](capturas/A1_entorno.png) ![A2 resultados](capturas/A2_resultados.png) ![A2 tiempos](capturas/A2_tiempos.png)

**Conclusiones**

1. Con scikit-learn la GPU no ayuda, porque sus modelos se calculan en la CPU. No he podido probar una GPU porque mi equipo no tiene, pero el cuaderno lo detecta y avisa de que solo hay CPU.

2. Usar más núcleos sí ayuda. Con `n_jobs=-1` el bosque pasó de 1,51 a 0,44 segundos. No tarda 16 veces menos porque repartir el trabajo también cuesta tiempo. En Colab hay pocos núcleos, así que allí la mejora sería menor.

3. Ridge rinde mucho peor que el bosque, con un R² de 0,133 frente a 0,831. Ridge solo traza líneas rectas y la humedad no se relaciona así con el índice. Sube hasta unos 27 puntos de humedad y luego baja. Por eso la correlación lineal entre humedad y índice sale 0,00. El bosque sí capta esa curva y la humedad es su variable más importante con un 0,67.

**Preguntas del cuaderno**

1. Los datos traen 42 filas con valores imposibles de humedad o pH. Un 999 de humedad sube la media a 31,76 mientras la mediana es 26,48. La media se deja arrastrar por los extremos y la mediana casi no.

2. Los nulos más altos están en el pH, con un 3,80 %. Al limpiar quedan 1535 filas de las 2000.

3. Para reutilizar solo la limpieza habría que copiar celdas sueltas, y eso es incómodo. Mejor sería tener una función en un fichero.

4. Si cambio el rango del pH no tendría forma automática de saber si he roto algo. Harían falta pruebas.

5. Dentro de seis meses me costaría reproducirlo porque no sé qué versiones de las librerías usé. Por eso hace falta un fichero con las versiones exactas.

6. Si una celda falla, solo puedo leer el error y repasar las celdas anteriores a mano. Un depurador lo haría mucho más fácil.

## 3. Parte B · Entornos aislados

![B1](capturas/B1_venv_falla.png) ![B2 instalación](capturas/B2_venv_instalacion.png) ![B2 resultado](capturas/B2_venv_ok.png) ![B3](capturas/B3_uv_falla.png) ![B4](capturas/B4_uv_ok.png) ![B5](capturas/B5_interprete.png)

**Qué falló y cómo lo corregí**

1. Con `venv` instalé `requirements.txt` y el script de verificación dijo que faltaba `seaborn`. El proyecto la usa pero nadie la había declarado. La instalé con pip, la añadí a `requirements.txt` y el script dijo Entorno correcto.

2. Con `uv` pasó lo mismo, porque `pyproject.toml` tampoco la declaraba. Lo arreglé con `uv add seaborn`. Así `uv` cambia el fichero y el `uv.lock` solo, sin que yo toque nada a mano.

3. Si la hubiera instalado solo con pip y no la hubiera apuntado, a mí me funcionaría y a un compañero le fallaría. Por eso hay que declararla en los dos sitios.

| Aspecto | venv + pip | uv |
|---|---|---|
| Comandos para crear el entorno e instalar | `python3 -m venv venv`, activarlo y `pip install -r requirements.txt` | `uv sync` |
| Fichero de dependencias | `requirements.txt` | `pyproject.toml` |
| Fichero de versiones exactas, el lock | `requirements.lock.txt`, con 45 líneas | `uv.lock` |
| Comando para añadir una librería | `pip install seaborn` y apuntarla a mano | `uv add seaborn` |
| Tiempo de instalación desde cero, sin caché | 50,9 s | 10,2 s |
| Ventajas e inconvenientes que he notado | Es lo de siempre y lo entiende todo el mundo. Hay que activar el entorno y apuntar las librerías a mano, y es más lento. | Es mucho más rápido y apunta las librerías solo. Con la caché tardó 0,3 s. Es una herramienta que hay que instalar aparte. |

El `requirements.txt` dice lo que necesita el proyecto, con versiones mínimas. El `requirements.lock.txt` dice lo que tengo instalado exactamente, para poder repetirlo igual en otro ordenador.

## 4. Parte C · Depuración

### 4.1 Errores sembrados

| Nº | Mensaje / síntoma | Tipo | Archivo:línea | Causa | Corrección | Commit |
|---|---|---|---|---|---|---|
| 1 | [ ] | [ ] | [ ] | [ ] | [ ] | `[hash]` |
| … | | | | | | |

**El error «engañoso»** (el traceback no señalaba la causa): ¿cuál fue y cómo lo localicé con la pila de llamadas? `[...]`

![C1](capturas/C1_...png) ![C2](capturas/C2_...png) ![C3](capturas/C3_...png)

### 4.2 Depurador avanzado

| Ejercicio | Técnica usada | Condición o configuración | Qué observé (respuestas) | Captura |
|---|---|---|---|---|
| 1 · iteración | Expression / Hit Count | `[i == 50]` · `[== ?]` | `acumulado` = [ ] · lectura [ ] · primera `i` con `acumulado > 1000`: [ ] | C4, C5 |
| 1 · paso a paso | Step Into/Out | — | Marcos de la pila en `_redondear`: [ ] · Set Value: total final [ ] | C4 |
| 2 · valor en dict/lista | Expression | `[...]` | Primera lectura de P03 con humedad < 16: [ ] · error: [ ] | C6 |
| 3 · longitud/estado | Expression / Hit Count | `[...]` | Hit Count para la 2.ª llamada: [ ] · error: [ ] | C7 |
| 4 · excepciones | Raised Exceptions · Logpoint | `[...]` | Ids de las filas rotas: [ ] | C8 |

Reflexión: ¿cuándo uso un punto de parada condicional, un Hit Count y un logpoint? `[...]` ¿Qué tienen en común los errores de los ejercicios 2 y 3 (objetos compartidos)? `[...]`

![C4](capturas/C4_...png) ![C5](capturas/C5_...png) ![C6](capturas/C6_...png) ![C7](capturas/C7_...png) ![C8](capturas/C8_...png)

## 5. Parte D · Imágenes con Pillow

![D1](capturas/D1_mosaico.png)

| Pregunta | Mi respuesta |
|---|---|
| Correlación de `brillo` con `humedad_pct` y con `materia_organica_pct`; ¿por qué ese signo? | [ ] |
| PNG frente a JPG: tamaño medio en disco y diferencia de brillo | [ ] |
| ¿Por qué `with Image.open` y `.convert`? | [ ] |
| ¿Por qué un tamaño común y qué le pasa a la proporción? | [ ] |

## 6. Parte E · Pruebas

### 6.1 Plan de pruebas (diseñado **antes** de programarlo)

| Función | Tipo de caso | Entrada | Resultado esperado | Prueba / escenario BDD | Resultado |
|---|---|---|---|---|---|
| [ ] | Normal | [ ] | [ ] | `[...]` | OK / FALLA |
| [ ] | Límite | [ ] | [ ] | `[...]` | OK / FALLA |
| [ ] | Error | [ ] | [ ] | `[...]` | OK / FALLA |
| … (mínimo 9 filas, 3 funciones) | | | | | |

### 6.2 Diagnóstico de las pruebas fallidas

| Prueba | Esperado | Obtenido | **Causa raíz** | Corrección (¿código o prueba?) |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

¿Cuántas causas raíz distintas había y cuántas pruebas fallaban? ¿Por qué corregir una causa arregla varias pruebas? `[...]`

![E1](capturas/E1_...png)

### 6.3 Tipos de prueba realizados

| Tipo | Herramienta | Pruebas que he escrito (ids) | Qué aporta / cuándo lo usaría | Dificultad |
|---|---|---|---|---|
| Estándar | pytest | [EST-..] | [ ] | [ ] |
| Parametrizada | parametrize | [PAR-..] | [ ] | [ ] |
| Con mocks | unittest.mock | [MOC-..] | [ ] | [ ] |
| De excepciones | pytest.raises | [EXC-..] | [ ] | [ ] |
| Por propiedades | hypothesis | [PRO-..] | [ ] | [ ] |
| Snapshot | syrupy | [SNA-..] | [ ] | [ ] |
| Doctests | doctest | [DOC-..] | [ ] | [ ] |
| Integración | fixtures | [INT-..] | [ ] | [ ] |
| Integración con BD real | Testcontainers | [TC-..] | [ ] | [ ] |
| Casos de prueba | pytest-bdd | [BDD-..] | [ ] | [ ] |
| Funcional / E2E | Playwright | [E2E-..] | [ ] | [ ] |

**Mocks:** explica con tus palabras la regla «se parchea donde se usa, no donde se define». `[...]`
**Propiedades:** ¿qué propiedad escribiste y qué caso raro podría encontrar hypothesis que a ti no se te ocurriría? `[...]`
**Snapshot:** ¿por qué no se debe hacer snapshot de datos aleatorios? `[...]`
**Testcontainers:** ¿qué aporta una base de datos real frente a SQLite? ¿Se ejecutó PostgreSQL o se saltó? ¿Por qué? `[...]`

### 6.4 BDD

Pega aquí el `.feature` completo de tu funcionalidad y explica cómo se enlaza con tu plan de pruebas:

```gherkin
[contenido de tu .feature]
```

![E5](capturas/E5_...png)

### 6.5 Resultados e informes

| Métrica | Valor |
|---|---|
| Pruebas ejecutadas / superadas / fallidas / saltadas | [ ] / [ ] / [ ] / [ ] |
| Cobertura total (líneas · ramas) | [ ] % · [ ] % |
| Tiempo total | [ ] s |

**Resumen generado por `scripts/resumen_informes.py`:**

```text
[pega aquí la salida]
```

![E2](capturas/E2_...png) ![E3](capturas/E3_pytest_html.png) ![E8](capturas/E8_cobertura.png) ![E6](capturas/E6_integracion.png) ![E7](capturas/E7_e2e.png)

**Líneas sin cubrir y por qué:** `[...]`

### 6.6 Prueba de mutación manual

| Error intencionado (archivo y cambio) | Pruebas que lo detectaron (y tipo) | Cómo lo revertí |
|---|---|---|
| [ ] | [ ] | `git restore ...` |
| [ ] | [ ] | `git restore ...` |

![E9](capturas/E9_...png)

### 6.7 Mismas pruebas, dos entornos

| | venv + pip | uv |
|---|---|---|
| Pruebas superadas | [ ] | [ ] |
| pandas / scikit-learn | [ ] | [ ] |

¿Hay diferencias? ¿Por qué podrían aparecer? `[...]`

## 7. Parte F · Documentación

- Docstrings completados: `[funciones]` (estilo Google). Salida de `comprobar_docstrings.py`: `[pegar]`
- ¿A quién va dirigida la guía de desarrollador? ¿Qué le faltaría a un manual de usuario o a una guía de administrador? `[...]`

![F1](capturas/F1_...png) ![F2](capturas/F2_...png)

## 8. Parte G · Empaquetado y distribución

![G1](capturas/G1_...png) ![G2](capturas/G2_...png) ![G3](capturas/G3_...png)

| Pregunta | Respuesta |
|---|---|
| ¿Qué hay (y qué no) dentro del wheel? ¿Por qué? | [ ] |
| Wheel frente a sdist | [ ] |
| ¿Por qué hay que probar la instalación desde otro directorio? | [ ] |

**Clasificación SemVer** (partiendo de `1.2.3`):

| N.º | Cambio | Versión | Justificación |
|---:|---|---|---|
| 1 | Errata en el mensaje de `media` | [ ] | [ ] |
| 2 | Nuevo método `parcelas()` | [ ] | [ ] |
| 3 | `evaluar` → `evaluar_modelo` sin alias | [ ] | [ ] |
| 4 | Parámetro opcional `semilla` en `guardar_muestras` | [ ] | [ ] |
| 5 | `NaN` → `None` en `error_medio_por_parcela` | [ ] | [ ] |
| 6 | Optimización sin cambio de resultados | [ ] | [ ] |
| 7 | Se elimina el soporte de Python 3.10 | [ ] | [ ] |
| 8 | Nuevo tipo de modelo `"gradiente"` | [ ] | [ ] |
| 9 | Validación del tamaño en `generar_imagen_muestra` | [ ] | [ ] |
| 10 | `pandas>=2.3` sin cambios de API | [ ] | [ ] |

**Versiones publicadas:**

| Versión | Cambio | PR | Etiqueta | Wheel |
|---|---|---|---|---|
| v0.1.0 | Primera versión funcional | [ ] | sí | `calidad_suelo-0.1.0-py3-none-any.whl` |
| v0.1.1 | [ ] | [ ] | [ ] | [ ] |
| v0.2.0 | [ ] | [ ] | [ ] | [ ] |

![G4](capturas/G4_...png) ![G5](capturas/G5_...png) ![G6](capturas/G6_...png)

**Preguntas:** ¿por qué una versión publicada es inmutable? ¿Qué ventaja tiene instalar desde una etiqueta frente a `main`? ¿Cómo evitarías romper a quien dependa de ti al renombrar una función? `[...]`

## 9. Parte H · Git

```text
[Pega aquí la salida de: git log --oneline --graph --all]
```

| Dato | Valor |
|---|---|
| Nº de commits | [ ] |
| Pull Requests fusionados | [ ] |
| Etiquetas | v0.1.0 · v0.1.1 · v0.2.0 |

![H1](capturas/H1_...png) ![H2](capturas/H2_...png)

## 10. Conclusiones

- Lo que más me ha costado de cada fase (depuración, imágenes, pruebas, documentación, empaquetado, Git): `[...]`
- ¿Qué tipo de prueba me ha parecido más útil y por qué? ¿Cuál menos? `[...]`
- ¿Qué haría diferente? `[...]`
