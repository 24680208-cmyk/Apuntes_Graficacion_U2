# Apuntes_Graficacion_U2

# UNIDAD 2: GRAFICACIÓN 2D

---

# Introducción General

La graficación bidimensional (2D) es una disciplina dentro de la computación gráfica que se encarga de la representación, manipulación y visualización de objetos en un espacio plano definido por dos dimensiones. Este espacio está determinado por un sistema de coordenadas cartesianas en el cual cada punto se describe mediante un par ordenado (x, y).

El estudio de la graficación 2D es fundamental debido a que constituye la base para el desarrollo de sistemas gráficos más complejos, como la graficación tridimensional (3D), la realidad virtual, la simulación interactiva y los motores gráficos modernos.

Además, la graficación 2D tiene una amplia variedad de aplicaciones prácticas, tales como:

- Desarrollo de videojuegos 2D
- Interfaces gráficas de usuario (GUI)
- Software de diseño gráfico
- Aplicaciones móviles
- Visualización de datos científicos
- Simulación de sistemas físicos
- Animación digital

Desde el punto de vista matemático, la graficación 2D se apoya fuertemente en el álgebra lineal, particularmente en el uso de vectores y matrices para representar y transformar objetos geométricos.

---

# Fundamentos Matemáticos de la Graficación 2D

## Sistema de Coordenadas Cartesianas

El sistema cartesiano permite ubicar puntos en el plano mediante dos ejes perpendiculares:

- Eje X (horizontal)
- Eje Y (vertical)

Cada punto se representa como:

P(x, y)

Donde:
- x representa la posición horizontal
- y representa la posición vertical

---

## Vectores en 2D

Un vector es una entidad matemática que posee magnitud y dirección. En graficación, los vectores se utilizan para representar desplazamientos, velocidades y transformaciones.

Ejemplo:
v = (vx, vy)

Los vectores son esenciales en operaciones como la traslación y la interpolación de movimientos.

---

## Álgebra Lineal

El álgebra lineal proporciona las herramientas necesarias para manipular objetos mediante matrices y vectores.

Conceptos clave:

- Multiplicación de matrices
- Transformaciones lineales
- Espacios vectoriales

---
# 2.1 Transformación Bidimensional

Las transformaciones bidimensionales son operaciones matemáticas que permiten modificar la posición, tamaño, orientación o forma de un objeto en el plano. Estas transformaciones se aplican a cada punto del objeto, generando una nueva representación del mismo.

Un punto se representa como:

(x, y) → (x', y')

---

## Clasificación de transformaciones

- Transformaciones rígidas: no cambian forma ni tamaño (traslación, rotación)
- Transformaciones de escala: cambian tamaño (escalamiento)
- Transformaciones de deformación: cambian forma (sesgado)

---

# 2.1.1 Traslación

## Teoría

La traslación consiste en mover un objeto en el plano sin modificar su forma ni tamaño.

Fórmulas:

x' = x + tx  
y' = y + ty  

---

## Ejemplo en Python (Pygame)

```python
import pygame

pygame.init()
pantalla = pygame.display.set_mode((600, 400))
x, y = 100, 100

while True:
    for evento in pygame.event.get():
        if evento.type == pygame.QUIT:
            pygame.quit()

    x += 1  # Movimiento

    pantalla.fill((0,0,0))
    pygame.draw.rect(pantalla, (255,0,0), (x, y, 50, 50))
    pygame.display.update()
```

# 2.1.2 Escalamiento

## Definición

El escalamiento modifica el tamaño de un objeto multiplicando sus coordenadas por factores de escala.


---
# Ejemplo en Python


```python
tam = 50
creciendo = True

if creciendo:
    tam += 1
    if tam > 100:
        creciendo = False
else:
    tam -= 1

pygame.draw.rect(pantalla, (0,255,0), (200, 200, tam, tam))
```
---

## Fórmulas

x' = x * sx  
y' = y * sy  

---

## Tipos

- Uniforme
- No uniforme

---

## Análisis avanzado

El escalamiento altera las proporciones relativas de los objetos cuando los factores son distintos.

---

## Casos especiales

- Escala negativa → reflexión
- Escala cero → colapso del objeto

---

## Aplicaciones

- Zoom
- Adaptación de interfaces
- Animaciones

---

# 2.1.3 Rotación

## Definición

La rotación consiste en girar un objeto alrededor de un punto fijo.

---


## Fórmulas

x' = x cos(θ) - y sin(θ)  
y' = x sin(θ) + y cos(θ)  

---

## Análisis profundo

La rotación se basa en la trigonometría y la geometría del círculo unitario.

---

## Propiedades

- Conserva forma
- Conserva tamaño
- Conserva área

---

## Aplicaciones

- Animaciones
- Simulaciones físicas
- Videojuegos
---

# Ejemplo en Python

```python
imagen = pygame.image.load("sprite.png")
angulo = 0

angulo += 1
imagen_rotada = pygame.transform.rotate(imagen, angulo)
pantalla.blit(imagen_rotada, (300,200))
```
---

# 2.1.4 Sesgado (Shear)

## Definición

El sesgado es una transformación que altera la forma de un objeto inclinándolo.

---

## Fórmulas

x' = x + shx * y  
y' = y + shy * x  

---

## Interpretación

Convierte figuras rectangulares en paralelogramos.

---

## Aplicaciones

- Efectos visuales
- Simulación de perspectiva
---
# Ejemplo

```python
puntos = [(100,100), (150,100), (150,150), (100,150)]

shx = 0.5
puntos_sesgados = [(x + shx*y, y) for x,y in puntos]

pygame.draw.polygon(pantalla, (0,0,255), puntos_sesgados)
```
---

# 2.2 Representación Matricial

## Importancia

Permite representar transformaciones de manera uniforme y eficiente.

---

## Coordenadas Homogéneas

(x, y) → (x, y, 1)

---

## Transformación general

P' = M × P

---

## Composición

Mtotal = M1 × M2 × M3

---

## Análisis

El orden de multiplicación afecta el resultado.

---

## Ejercicio: Control con teclado

Este ejercicio permite aplicar traslación en tiempo real.

---

## Objetivo

- Aplicar teoría a práctica
- Comprender interacción

---

# Ejemplo en Python

```python
import numpy as np

punto = np.array([2, 3, 1])

traslacion = np.array([
    [1, 0, 5],
    [0, 1, 2],
    [0, 0, 1]
])

resultado = traslacion.dot(punto)
print(resultado)
```
---

# Ejercicio: Control con teclado

```python
for evento in pygame.event.get():
    if evento.type == pygame.KEYDOWN:
        if evento.key == pygame.K_LEFT:
            x -= 10
        if evento.key == pygame.K_RIGHT:
            x += 10
        if evento.key == pygame.K_UP:
            y -= 10
        if evento.key == pygame.K_DOWN:
            y += 10
```
---

# 2.3 Curvas

## Importancia

Permiten representar formas suaves.

---

# 2.3.1 Bézier

## Definición

Curvas definidas por puntos de control.

# Ejemplo

```python
def bezier(p0, p1, p2, t):
    x = (1-t)**2 * p0[0] + 2*(1-t)*t*p1[0] + t**2*p2[0]
    y = (1-t)**2 * p0[1] + 2*(1-t)*t*p1[1] + t**2*p2[1]
    return (x, y)

p0 = (100,300)
p1 = (300,100)
p2 = (500,300)

for t in range(100):
    punto = bezier(p0,p1,p2,t/100)
    pygame.draw.circle(pantalla,(255,255,255),(int(punto[0]),int(punto[1])),2)
```
---

## Propiedades

- Suavidad
- Control preciso

---

## Aplicaciones

- Diseño gráfico
- Tipografía

---

# 2.3.2 B-Spline

## Definición

Generalización de Bézier.

---

## Ventajas

- Control local
- Mayor suavidad

---

# Animación con curva

```python
t += 0.01
pos = bezier(p0,p1,p2,t)
pygame.draw.circle(pantalla,(255,0,0),(int(pos[0]),int(pos[1])),10)
```
---

# Animacion

## Paso 1
Primero abrí Blender y seleccioné la opción de animación 2D.  
Elegí esa opción porque ahí ya viene activada la herramienta Grease Pencil, que es la que permite dibujar directamente en la pantalla y trabajar cuadro por cuadro en la animación.

También me fijé en la pantalla para ubicar bien el área donde iba a dibujar y la línea de tiempo, ya que iba a estar trabajando con ambas durante todo el proceso.

---

## Paso 2
Después importé una imagen de referencia que tenía las poses del walk cycle del oso.

La coloqué en el área de trabajo para poder verla todo el tiempo mientras dibujaba.  
Esa imagen me sirvió como guía para entender cómo debía ir el movimiento en cada pose, sobre todo en las piernas, los brazos y la posición del cuerpo.

---

## Paso 3
Con la referencia ya colocada, comencé a dibujar mi personaje.

En el primer frame hice un dibujo sencillo del oso, marcando la forma general del cuerpo.  
No agregué muchos detalles en este punto, solo lo necesario para tener una base y poder continuar con las demás poses.


<img width="960" height="492" alt="image" src="https://github.com/user-attachments/assets/66341382-455c-4883-9614-d8c8f8085df6" />


---

## Paso 4
Luego me pasé al siguiente frame y dibujé la segunda pose.

Para hacer esta pose, observé la referencia y acomodé el cuerpo del oso en una posición similar, principalmente ajustando las piernas y los brazos, ya que son los que cambian más en el movimiento.

<img width="960" height="562" alt="image" src="https://github.com/user-attachments/assets/be409ab6-971a-42ad-b286-20dfb361faa9" />


---

## Paso 5
Después avancé al siguiente frame y dibujé la tercera pose.

Seguí el orden de la referencia para mantener la secuencia del movimiento.  
Fui tratando de que el dibujo se pareciera al anterior, pero cambiando la posición según la pose.


<img width="960" height="486" alt="image" src="https://github.com/user-attachments/assets/6b6e3871-795f-4e80-88ca-bc63b809a808" />

---

## Paso 6
En el siguiente frame realicé la cuarta pose.

Aquí volví a observar la referencia para colocar correctamente las extremidades del personaje y mantener la forma general del oso.

<img width="954" height="564" alt="image" src="https://github.com/user-attachments/assets/2bfcc4e0-f88c-43bc-a8dd-9bbb85ece534" />


---

## Paso 7
Luego continué con la quinta pose.

Seguí el mismo proceso: observar la referencia y dibujar al personaje en esa posición, cuidando que el estilo del dibujo fuera el mismo en todos los cuadros.


<img width="960" height="560" alt="image" src="https://github.com/user-attachments/assets/1a32f68f-5638-4690-9fbc-64bbfa1a7c22" />

---

## Paso 8
Después hice la sexta pose en el siguiente frame.

En este punto ya tenía varias poses dibujadas, así que mantuve la forma del personaje para que no cambiara entre un cuadro y otro.


<img width="960" height="563" alt="image" src="https://github.com/user-attachments/assets/bac660c5-ad3b-4eae-b6c9-84a42665d69b" />

---

## Paso 9

Finalmente realicé la octava pose en otro frame.

Con esta pose completé toda la secuencia del walk cycle, ya que la referencia tenía 8 poses en total.

<img width="960" height="562" alt="image" src="https://github.com/user-attachments/assets/578af557-7390-4c50-a799-aeaa51fd7e8d" />

---

## Paso 10
Una vez que terminé de dibujar todas las poses, las dejé organizadas en la línea de tiempo.

Cada dibujo quedó en un frame diferente y acomodado en orden, para que al reproducirse uno tras otro se formara el movimiento del personaje caminando.

<img width="1920" height="1096" alt="image" src="https://github.com/user-attachments/assets/682c0240-dbee-45b8-b695-8590d63259fc" />


---

## Paso 11
Al terminar de colorear todas las poses, la animación ya estaba completa con el personaje en cada frame.

---

## Paso 15
El resultado final fue un walk cycle compuesto por 8 poses del oso, dibujadas cuadro por cuadro utilizando una imagen de referencia y posteriormente coloreadas para darles mejor presentación.

![walk_cycle_small](https://github.com/user-attachments/assets/c18177b7-0612-414b-a857-e551367fc886)

---


# 2.4 Fractales

## Definición

Estructuras autosimilares generadas iterativamente.

---

## Propiedades

- Autosimilitud
- Complejidad infinita

---

## Aplicaciones

- Naturaleza
- Videojuegos
- Arte

---
# Ejemplo: Sierpinski

import turtle

```python
def sierpinski(tamano, nivel):
    if nivel == 0:
        for _ in range(3):
            turtle.forward(tamano)
            turtle.left(120)
    else:
        sierpinski(tamano/2, nivel-1)
        turtle.forward(tamano/2)
        sierpinski(tamano/2, nivel-1)
        turtle.backward(tamano/2)
        turtle.left(60)
        turtle.forward(tamano/2)
        turtle.right(60)
        sierpinski(tamano/2, nivel-1)

sierpinski(200, 3)
turtle.done()
```
---

# 2.5 Fuentes

## Definición

Representación gráfica de caracteres.

---

## Construcción

Basada en curvas Bézier.

---

## Importancia

- Legibilidad
- Diseño


# Fuentes de texto

```python
fuente = pygame.font.SysFont("Arial", 30)
texto = fuente.render("Hola Mundo", True, (255,255,255))
pantalla.blit(texto, (200,100))
```

---

# CONCLUSIÓN GENERAL 

La graficación 2D representa un componente esencial dentro del campo de la computación moderna, ya que permite la representación visual de información de manera clara, eficiente y estructurada. A lo largo del desarrollo de esta unidad se abordaron los fundamentos matemáticos que permiten comprender cómo se manipulan los objetos dentro de un plano bidimensional.

Las transformaciones bidimensionales, como la traslación, el escalamiento, la rotación y el sesgado, constituyen herramientas fundamentales para modificar objetos gráficos, permitiendo desde simples desplazamientos hasta complejas deformaciones. Estas transformaciones, al ser representadas mediante matrices, facilitan su implementación computacional y permiten combinar múltiples operaciones en una sola, optimizando así el rendimiento de los sistemas gráficos.

Asimismo, el estudio de curvas como las de Bézier y B-Spline amplía considerablemente las capacidades de representación gráfica, permitiendo modelar formas suaves y complejas que son esenciales en áreas como el diseño gráfico, la animación y la creación de interfaces visuales. Por otro lado, los fractales introducen una perspectiva más avanzada, demostrando cómo estructuras altamente complejas pueden generarse a partir de reglas matemáticas simples mediante procesos iterativos.

Finalmente, el uso y creación de fuentes tipográficas resalta la importancia de la representación textual dentro de los sistemas gráficos, integrando aspectos estéticos y funcionales que mejoran la experiencia del usuario.

En conjunto, todos estos elementos conforman una base sólida para el desarrollo de aplicaciones gráficas modernas, videojuegos, simuladores y sistemas interactivos, consolidando la graficación 2D como una disciplina clave dentro de la ingeniería en sistemas computacionales.
