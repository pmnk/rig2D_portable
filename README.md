# Rig2D (prototipo)

Da movimiento a un dibujo 2D por capas, sin tener que hacer el rigging a mano, y lo guarda en un archivo `.pmnk`.

![Rig2D con el personaje de ejemplo](captura.png)

## Descarga

1. Descarga **[Rig2D-v0.0.1-portable.zip](https://github.com/pmnk/pmnk_rig2d_portable/raw/main/Rig2D-v0.0.1-portable.zip)** y descomprímelo.
2. Abre `Rig2D.exe`. No hace falta instalar nada.
3. Pulsa «Ver un ejemplo» o arrastra tu dibujo a la ventana.

Necesita Windows de 64 bits y una tarjeta gráfica con OpenGL 3.3.

## Cómo preparar el dibujo

- Un PSD en RGB, a 8 o 16 bits, o varios PNG del mismo tamaño ordenados por nombre, de atrás a delante.
- Cada parte en su capa: cara, pelo de delante y de detrás, cejas, cuerpo, brazos y, de cada ojo, blanco, iris, pestañas y ojo cerrado.
- La boca, dos veces: cerrada y abierta. La lengua, aparte.
- Con lo de detrás también pintado: la cara sigue debajo del flequillo.
- Los nombres de las capas pueden ir en español, inglés, japonés o chino.

`ejemplos/chibi.psd` sirve de modelo.

## Estado

Es una versión de prueba: guarda una copia de tu dibujo original. El programa está solo en español y todavía no tiene deshacer.

Licencias de las librerías: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)
