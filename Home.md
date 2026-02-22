# Escenario Procedural — Blender Python Script
---

##  Descripción General

Este script genera de forma completamente procedural un escenario de tipo **pasillo curvo** (estilo cyberpunk / túnel de neón) directamente en el viewport de Blender, sin necesidad de modelado manual. Mediante un bucle iterativo y la función matemática **seno**, se construyen:

- Paredes laterales segmentadas con alternancia de materiales oscuros y de acento neón.
- Un suelo continuo adaptado a la curvatura del pasillo.
- Una **cámara animada** (*walking camera*) que recorre el pasillo siguiendo su trayectoria curva.
- Iluminación solar global para visualización inmediata.

El diseño es paramétrico: modificando unas pocas variables se puede alterar completamente la forma, longitud, ancho y velocidad de curvatura del escenario.

---

## Lógica del Script

El script sigue un pipeline lineal de 6 etapas que interactúan directamente con la **base de datos interna de Blender** (`bpy.data`) y su sistema de **operadores** (`bpy.ops`):

```
[Limpieza de escena]
      ↓
[Creación de materiales en bpy.data.materials]
      ↓
[Bucle procedural: seno(i) → posición X de cada segmento]
      ↓
[Instanciación de mallas primitivas: cubos + planos]
      ↓
[Animación de cámara: keyframes en location + rotation_euler]
      ↓
[Adición de luz solar]
```

La curva del pasillo se calcula con la fórmula:

```
x_offset = sin(i × frecuencia) × amplitud
```

Donde `i` es el índice del bloque actual. La cámara sigue la misma ecuación interpolada en el tiempo, y su rotación se deriva del **coseno** (derivada del seno) para que siempre apunte en la dirección tangente al pasillo.

---

##  Análisis de Funciones

### `crear_material(nombre, color_rgb)`

Crea y registra un material nuevo en el datablock de materiales de Blender.

| Parámetro   | Tipo          | Descripción                                              |
|-------------|---------------|----------------------------------------------------------|
| `nombre`    | `str`         | Nombre identificador del material en `bpy.data.materials`|
| `color_rgb` | `tuple[float]`| Tupla de 3 valores float en rango `[0.0, 1.0]` (R, G, B)|

**Retorna:** `bpy.types.Material` — referencia al objeto material creado.

**API utilizada:**

```python
bpy.data.materials.new(name=nombre)   # Crea el datablock del material
mat.diffuse_color = (*color_rgb, 1.0) # Establece color RGBA (alpha = 1.0 opaco)
```

> **Nota técnica:** `diffuse_color` opera en el espacio de color lineal de Blender. Los valores se asignan como RGBA mediante *unpacking* de la tupla RGB con alpha fijo en `1.0`.

---

### `generar_escenario_curvo()`

Función principal. Orquesta la construcción completa del escenario. No recibe parámetros externos; los valores de configuración están definidos como variables locales al inicio del cuerpo de la función.

#### Etapa 1 — Limpieza de escena

```python
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()
```

Selecciona y elimina **todos los objetos** presentes en la escena activa antes de construir el nuevo escenario, garantizando un estado limpio en `bpy.context.scene`.

#### Etapa 2 — Definición de materiales

```python
mat_base   = crear_material("ParedOscura", (0.05, 0.05, 0.05))  # Casi negro
mat_acento = crear_material("NeonAzul",    (0.0,  0.8,  1.0))   # Cian brillante
```

#### Etapa 3 — Parámetros de la curva

| Variable     | Valor por defecto | Descripción                                      |
|--------------|:-----------------:|--------------------------------------------------|
| `largo`      | `30`              | Número de segmentos (bloques) del pasillo        |
| `ancho_via`  | `4`               | Semiancho del pasillo (distancia eje-pared)      |
| `amplitud`   | `6`               | Amplitud máxima de la curva en el eje X          |
| `frecuencia` | `0.2`             | Frecuencia angular de la función seno            |

#### Etapa 4 — Construcción procedural

Por cada iteración `i`, se instancian **3 objetos** con `bpy.ops.mesh.primitive_*`:

| Objeto         | Primitiva             | Posición X                   | Material               |
|----------------|-----------------------|------------------------------|------------------------|
| Pared izquierda| `primitive_cube_add`  | `x_offset - ancho_via`       | Alternado (`mat_base` / `mat_acento`) |
| Pared derecha  | `primitive_cube_add`  | `x_offset + ancho_via`       | `mat_base`             |
| Suelo          | `primitive_plane_add` | `x_offset` (centrado)        | `mat_base`             |

Las paredes se escalan en Z (`scale.z = 1.5`) para dar altura. El suelo se escala en X e Y para cubrir el ancho de la vía sin dejar huecos entre segmentos.

```python
# Acceso al objeto recién creado tras cada operador
obj = bpy.context.active_object
obj.data.materials.append(material)
obj.scale.z = 1.5
```

> `bpy.context.active_object` siempre apunta al último objeto instanciado por un operador `primitive_*`.

#### Etapa 5 — Cámara animada (*Walking Camera*)

```python
bpy.ops.object.camera_add(location=(0, -5, 1.7))
cam = bpy.context.active_object
bpy.context.scene.camera = cam
```

La cámara se define como la **cámara activa de la escena**. La animación se genera insertando un keyframe por cada frame del rango `[1, 250]`:

```python
cam.location = (x_pos, y_pos, 1.7)         # Altura de ojo humano (1.7 u.)
cam.rotation_euler = (math.radians(85),     # Inclinación leve hacia adelante
                      0,
                      -look_angle)          # Giro en Z según tangente del seno

cam.keyframe_insert(data_path="location",       frame=f)
cam.keyframe_insert(data_path="rotation_euler", frame=f)
```

La dirección de giro se calcula como:

```
look_angle = cos(progreso × frecuencia) × 0.5
```

Esto hace que la cámara gire suavemente siguiendo la tangente de la curva sinusoidal.

#### Etapa 6 — Iluminación

```python
bpy.ops.object.light_add(type='SUN', location=(0, 0, 10))
bpy.context.active_object.data.energy = 2
```

Añade una luz de tipo **Sol** (*Sun*) con energía `2` unidades. Este tipo de luz es direccional e independiente de su posición, por lo que ilumina el escenario completo uniformemente.

---

## Instrucciones de Ejecución

### Desde el Text Editor de Blender

1. Abre Blender y cambia uno de los editores al **Text Editor** (`Shift + F11`).
2. Haz clic en **New** para crear un texto nuevo.
3. Pega el contenido completo del script o usa **Open** para cargarlo desde disco.
4. Presiona **Run Script** (▶) o el atajo `Alt + P`.

```
Blender > Text Editor > [Pegar script] > Alt+P
```

5. El escenario se generará automáticamente en la escena 3D. Navega al viewport 3D para verlo.

---

##Personalización

Para modificar el escenario, ajusta las variables al inicio de `generar_escenario_curvo()`:

```python
largo      = 30    # ↑ Más bloques = pasillo más largo
ancho_via  = 4     # ↑ Mayor valor = pasillo más ancho
amplitud   = 6     # ↑ Mayor valor = curvas más pronunciadas
frecuencia = 0.2   # ↑ Mayor valor = curvas más frecuentes / cerradas
```

---

## Vista Previa del Resultado
<img width="561" height="351" alt="image" src="https://github.com/user-attachments/assets/e773b565-8725-4941-be99-d923ada4e0fd" />
<img width="614" height="317" alt="image" src="https://github.com/user-attachments/assets/244d681d-93ca-48fb-8079-eb5cd0e28661" />

---
# **[escenarioprocedurall.txt](https://github.com/user-attachments/files/25466519/escenarioprocedurall.txt)**

