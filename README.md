# PIM_RIGD2D (prototipo)

Dibuja un personaje 2D por capas, o abre uno ya hecho, y le da movimiento sin tener que hacer el rigging a mano. Lo guarda en un archivo `.pmnk`. Es gratis y no necesita otros programas.

![PIM_RIGD2D con el personaje de ejemplo](captura.png)

## Descarga

1. Descarga **[PIM_RIGD2D-v0.0.1-portable.zip](https://github.com/pmnk/rig2D_portable/raw/main/PIM_RIGD2D-v0.0.1-portable.zip)** y descomprímelo.
2. Abre `PIM_RIGD2D.exe`. No hace falta instalar nada.
3. Pulsa «Ver un ejemplo», arrastra tu dibujo a la ventana o empieza uno con «Nuevo».

Necesita Windows de 64 bits y una tarjeta gráfica con OpenGL 3.3.

## Qué hace

- **Reconoce las capas** de un PSD, o de varios PNG del mismo tamaño, y sabe cómo se mueve cada una.
- **Mueve el personaje:** gira la cabeza con volumen, balancea el pelo, parpadea, habla y cambia de expresión.
- **Dibuja desde cero:** pincel, goma, relleno, simetría, capas y deshacer. «Lo que falta» crea cada pieza en su sitio.
- **Guarda** el modelo en `.pmnk`, con su autor y lo que permite, o el dibujo en `.psd`.
- **Actualiza** el dibujo desde un PSD cambiado sin perder los ajustes.

## Cómo preparar el dibujo

- Un PSD en RGB, a 8 o 16 bits, o varios PNG del mismo tamaño ordenados por nombre, de atrás a delante.
- Cada parte en su capa: cara, pelo de delante y de detrás, cejas, cuerpo, brazos y, de cada ojo, blanco, iris, pestañas y ojo cerrado.
- La boca, dos veces: cerrada y abierta. La lengua, aparte.
- Con lo de detrás también pintado: la cara sigue debajo del flequillo.
- Los nombres de las capas pueden ir en español, inglés, japonés o chino.
- Los dos ojos, cejas, orejas o brazos pueden ir en una sola capa: se separan solos.

`ejemplos/chibi.psd` sirve de modelo.

## Estado

Es una versión de prueba: guarda una copia de tu dibujo original. El programa está solo en español y todavía no sigue la cara con la cámara.

Licencias de las librerías: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)
