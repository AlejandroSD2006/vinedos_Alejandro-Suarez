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

| Nº | Mensaje o síntoma | Tipo | Archivo:línea | Causa | Corrección | Commit |
|---|---|---|---|---|---|---|
| 1 | `SyntaxError: expected ':'` | Sintaxis | `datos/repositorio.py:52` | Faltaban los dos puntos al final de la línea que define `filtrar_por_parcela` | Añadir los dos puntos | `66f434a` |
| 2 | `ValueError: time data "2024-01-01" doesn't match format "%d/%m/%Y"` | Dato o formato | `datos/repositorio.py:49` | El código esperaba fechas como día/mes/año y el fichero las trae como año-mes-día | Cambiar el formato a `%Y-%m-%d` | `1ac448e` |
| 3 | `KeyError: ['conductividad'] not in index` | Nombre | `config.py:140` | En la lista de columnas se llamaba `conductividad` y en el fichero es `conductividad_ds_m` | Poner el nombre correcto | `f5ddc5f` |
| 4 | `ValueError: inconsistent numbers of samples: [1614, 2000]` | Lógica | `preprocesado.py:97` | `preparar_matriz` quitaba los nulos de `X` pero no de `y`, y quedaban con distinto número de filas | Quitar los nulos de las dos a la vez | `a203610` |

**El error engañoso.** Fue el número 4. El mensaje sale en `train_test_split`, dentro de `dividir_y_escalar`, y parece que falla ahí. Pero allí solo se nota el problema. Subiendo por la pila de llamadas hasta `preparar_matriz` y mirando `X.shape` y `y.shape` en la consola de depuración vi 1614 filas en `X` y 2000 en `y`. Ahí estaba la causa, dos funciones antes de donde avisaba el error.

Después de arreglar estos cuatro el programa termina y guarda los resultados, con un R² de 0,8062. Pero que no falle no significa que esté bien. Quedan dos errores escondidos, el filtro de rangos y el escalador, que se ven en la Parte E con las pruebas.

![C1](capturas/C1_...png) ![C2](capturas/C2_...png) ![C3](capturas/C3_...png)

### 4.2 Depurador avanzado

| Ejercicio | Técnica usada | Condición o configuración | Qué observé | Captura |
|---|---|---|---|---|
| 1 · iteración | Expression y Hit Count | `i == 50` y Hit Count `== 51` | Con `i == 50` el `acumulado` vale 818,75 y la lectura es la 50, de la parcela P03 con humedad 19,0. La primera parada de `acumulado > 1000` es en `i = 61` con 1006,25. Al poner `acumulado` a 0 en `i == 50` el total final baja de 1887,5 a 1068,75 | C4, C5 |
| 1 · paso a paso | Step Into y Step Out | Sin condición | Dentro de `_redondear` veo 6 marcos: `_redondear`, `calcular_deficit`, `litros_acumulados`, `ejercicio_1`, `main` y el módulo | C4 |
| 2 · valor en dict o lista | Expression | `lectura["parcela_id"] == "P03" and lectura["humedad_pct"] < 16` | La primera lectura de P03 con humedad menor de 16 es la de id 56, con 15,5. El error es que todas las parcelas compartían un mismo diccionario | C6 |
| 3 · longitud o estado | Expression y Hit Count | `i == 0 and len(ventana_actual) > 0` y Hit Count `== 26` | Se detiene en la segunda llamada, con `ventana_actual` ya con 5 valores. El Hit Count para la primera lectura de la segunda llamada es 26, porque la primera llamada visita 25. El error es el argumento mutable por defecto | C7 |
| 4 · excepciones | Raised Exceptions y Logpoint | Logpoint `Procesando fila {fila["id"]} · humedad={fila["humedad_pct"]}` | Las filas rotas tienen id 37, 63 y 88. Falla con `could not convert string to float` y en la primera `i` y el id valen 37 | C8 |

Respuestas a las preguntas del ejercicio:

1. En el ejercicio 1 el Hit Count correcto es 51 y no 50, porque `i` empieza en 0 y la visita 51 es la iteración `i == 50`.

2. En el ejercicio 2 la parada por `parcela not in resumen` salta 6 veces, con las lecturas de id 0 a 5, una por cada parcela nueva. En la segunda parada `resumen["P01"] is resumen["P02"]` da `True`, o sea que son el mismo diccionario. La condición `len(datos["alertas"]) >= 3` para primero en la lectura 24, de la parcela P01, con las alertas 0, 10 y 23. No es normal, porque esas alertas son de P01, P05 y P06 y no solo de P01, ya que todas comparten la lista.

3. En el ejercicio 3 el valor por defecto de un parámetro lo crea Python una sola vez, cuando define la función. Por eso la lista seguía viva en la segunda llamada, con los 5 valores sobrantes de la primera. Lo arreglé con `None` y creando la lista dentro de la función.

4. En el ejercicio 4 un logpoint se diferencia de un `print` en que no hay que tocar el código ni acordarse de borrarlo después, y el programa no se para.

Los tres errores de los ejercicios 2, 3 y 4 están corregidos en los commits `08156b6`, `cc2ba70` y `4761945`, y las cuatro comprobaciones muestran ✅.

**Reflexión**

1. Un punto de parada condicional me sirve cuando solo me interesa un caso concreto, por ejemplo una parcela o un valor raro. El Hit Count me sirve cuando sé el número de vuelta en que pasa algo. El logpoint me sirve para ver valores sin parar, sobre todo en un bucle largo.

2. Para el bucle de 10.000 vueltas que falla en la 7.342 pondría un punto de parada con la condición `i == 7342`, o un Hit Count de 7343, y así llego directo sin pulsar F10 miles de veces. Si no conozco la vuelta, activo Raised Exceptions y para solo cuando falla.

3. Los errores de los ejercicios 2 y 3 tienen en común que un objeto se comparte sin querer. En uno es un diccionario que usan todas las parcelas y en el otro una lista que se crea una vez y vive entre llamadas. El resultado es que se arrastran datos de un sitio a otro.

4. Con `justMyCode` en `false` el depurador entra también en el código de las librerías, y me interesaría si el fallo parece venir de pandas. El inconveniente es que la pila se llena de pasos ajenos y cuesta más orientarse.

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
