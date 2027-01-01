# Pupila

Nodo de ComfyUI que encuentra **todos los ojos de una imagen**, haya las caras que haya, y entrega sus máscaras
para cualquier detallador. No pinta ni detalla nada: dice dónde están los ojos y por qué descarta los que descarta.

**El modelo que usa, `buffalo_l`, es solo para investigación no comercial**, según InsightFace, su autor. Pupila no
lo incluye, no lo descarga ni enlaza a su descarga: lo pones tú.

## Cómo se instala

Necesita Python 3.10 o posterior y, en el entorno de tu ComfyUI, `insightface` y `onnxruntime`. No instala nada: si
falta algo, el nodo lo dice.

1. Instálalo de una de estas dos maneras. Con las dos a la vez, ComfyUI lo cargaría dos veces:

   - **Con ComfyUI-Manager:** busca `Pupila`, pulsa «Install» y elige la versión con número, no `nightly`.
   - **Con git,** en la carpeta `custom_nodes` de ComfyUI:

     ```
     git clone https://github.com/JoseGomezFreelance/ComfyUI-JGF-Pupila.git
     ```

2. Copia `det_10g.onnx` y `2d106det.onnx`, de tu `buffalo_l`, en `ComfyUI/models/insightface/models/buffalo_l/`.
3. Reinicia ComfyUI y añade el nodo `Pupila`, que está en la categoría del mismo nombre.

## Cómo se usa

| Entrada | De partida | Límites | Qué hace |
|---|---|---|---|
| `imagen` | — | — | la imagen, o un lote del mismo tamaño |
| `margen` | 0,0 | 0 a 1 | ensancha la máscara, en fracción del ancho del ojo |
| `suavizado` | 0,2 | 0 a 1 | degrada el borde, en fracción del ancho del ojo |
| `ojo_minimo` | 12 | 0 a 1000 | descarta los ojos con menos píxeles de ancho |
| `umbral` | 0,5 | 0 a 1 | descarta las caras con menos puntuación |
| `ojos_dudosos` | no | — | admite los ojos que pasan los controles por poco |
| `busqueda` | no | — | mira la imagen otra vez, a más tamaño, para ver caras pequeñas |

| Salida | Tipo | Qué lleva |
|---|---|---|
| `mascaras_por_cara` | MASK | una máscara por cada cara con algún ojo usable, o una vacía si no hay ninguna |
| `mascara_por_imagen` | MASK | una máscara por imagen, con todos sus ojos usables |
| `informe` | STRING | qué ha encontrado, qué ha descartado y por qué |
| `datos` | STRING | lo mismo, en JSON |
| `n_caras` | INT | las caras numeradas de todo el lote |
| `n_ojos` | INT | los ojos usables de todo el lote |

- **Con `MaskToSEGS`, de Impact Pack:** si pones `combined` en «no», baja `drop_size` de 10 a 5. Con 10 puede perder,
  sin avisar, los ojos que no llegan a esa altura en píxeles.
- **Con multitudes de caras pequeñas:** pon `ojo_minimo` en 6, `umbral` en 0,30 y `ojos_dudosos` en «sí». En una prueba,
  bajar los dos primeros subió los ojos usables de 108 a 219. No sirve para cualquier imagen: con un umbral tan bajo pueden salir caras falsas.

## Qué toca y a qué se conecta

Solo lee los dos modelos y, si existe, `huellas_propias.txt`. No guarda nada y no se conecta a nada, pero conviene
saber tres cosas:

- **Comprueba el modelo antes de cargarlo.** Si su huella SHA-256 no es la que Pupila tiene anotada, no lo carga. Las
  anotadas prueban que el fichero no ha cambiado, no que sea el oficial. Si tu copia es otra y te fías de ella, anótala
  en `huellas_propias.txt`, junto a los modelos, con el nombre y la huella en una línea:

  ```
  det_10g.onnx    <64 caracteres hexadecimales>
  ```

- **Apaga la telemetría de `onnxruntime`,** y eso afecta a todo el proceso de ComfyUI. Si no puede apagarla, no carga el
  modelo.
- **`albumentations` puede consultar pypi.org.** No es de Pupila: la carga `insightface` por dentro. Pupila lo evita, pero
  llega tarde si otro nodo la ha cargado antes. Para evitarlo siempre, define la variable de entorno
  `NO_ALBUMENTATIONS_UPDATE` con el valor `1` antes de arrancar ComfyUI.

**Puedes comprobar que no sale a la red** desde la carpeta de Pupila, con el Python de tu ComfyUI y una imagen PNG de
8 bits. El programa apunta e impide cada intento de conexión hecho desde Python:

```
python comprobar_red.py --comfyui "<carpeta de ComfyUI>" --imagen "<imagen.png>"
```

## Límites conocidos

- **Un ojo tapado puede salir como bueno.** El modelo coloca siempre los dos ojos y se inventa el que no ve.
- **Los ojos de anime, o muy grandes, salen mal.** El modelo solo conoce caras reales.
- **Las caras estiradas también salen mal.** Iguala el tamaño de las imágenes de un lote recortando o rellenando.
- Solo se ha probado con `insightface` 0.7.3 y `onnxruntime` 1.22.0. Con otras versiones, lo avisa en el informe.
- Pide siempre la CPU. Si un modelo usa otra cosa, el informe lo dice.
- Supone que los nodos se ejecutan de uno en uno, como hace ComfyUI.
- Si `NO_ALBUMENTATIONS_UPDATE` ya valía `1`, el aviso de que la variable «llega tarde» es una falsa alarma.

## Desarrollo

El nodo se explica en [docs/esquema.md](docs/esquema.md). Las pruebas no necesitan ComfyUI ni los modelos, y se lanzan
con `python3 -m unittest discover -s tests`.

## Licencia

Copyright (C) 2026 José Gómez Freelance (JGF). GPL-3.0-or-later: el texto completo está en [LICENSE](LICENSE). No
cubre el modelo, que tiene su propia licencia.
