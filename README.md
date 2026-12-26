# PIM_RIG2D (prototipo)

Dibuja un personaje 2D por capas, o abre uno ya hecho, y le da movimiento sin tener que hacer el rigging a mano. Lo guarda en un archivo `.pmnk`. Es gratis, no necesita otros programas y está en español, inglés, japonés y chino.

Página: [pmnkvt.com/rig2d](https://pmnkvt.com/rig2d). Guía paso a paso, con clips: [pmnkvt.com/rig2d/guide](https://pmnkvt.com/rig2d/guide)

![PIM_RIG2D con la tarjeta «Tu cámara»: el personaje de ejemplo gira la cabeza igual que la cara](captura.png)

## Descarga

1. Descarga **[PIM_RIG2D-v0.0.3-portable.zip](https://github.com/pmnk/rig2D_portable/raw/main/PIM_RIG2D-v0.0.3-portable.zip)** y descomprímelo.
2. Abre `PIM_RIG2D.exe`. No hace falta instalar nada, pero deja la carpeta `camara` a su lado: con ella lee tu cara.
3. Pulsa «Ver un ejemplo», arrastra tu dibujo a la ventana o empieza uno con «Nuevo».

Necesita Windows de 64 bits y una tarjeta gráfica con OpenGL 3.3.

## Qué hace

- **Reconoce las capas** de un PSD, o de varios PNG del mismo tamaño, y sabe cómo se mueve cada una.
- **Mueve el personaje:** gira la cabeza con volumen, balancea el pelo, parpadea, habla y cambia de expresión.
- **Tu cámara:** el personaje sigue tu cara para ver cómo quedará en directo. La imagen no se guarda ni sale de tu equipo.
- **Modo Avanzado:** mallas y cadenas con puntos que mueves tú, acciones propias y física para lo que cuelga.
- **¿Cómo funciona?:** nueve lecciones cortas, con un clip que hace cada paso.
- **Dibuja desde cero:** pincel, goma, relleno, simetría, capas en grupos y deshacer. «Lo que falta» crea cada pieza en su sitio.
- **Guarda** el modelo en `.pmnk`, con su autor y lo que permite, o el dibujo en `.psd`.
- **Actualiza** el dibujo desde un PSD cambiado sin perder los ajustes.
- **Copia sola** lo que no has guardado: si se va la luz, al abrirlo lo recuperas.
- **Se actualiza** desde el propio programa. Si vienes de la 0.0.2, descarga esta a mano; las siguientes ya se instalan solas.
- **Sale en directo** con [VRM Tracker](https://pmnkvt.com) 0.2.6 o posterior: abre el `.pmnk`, lo mueve con tu cámara o con el ratón y lo manda a OBS. Los modelos que usan el modo Avanzado necesitarán su próxima versión.

## Cómo preparar el dibujo

- Un PSD en RGB, a 8 o 16 bits, o varios PNG del mismo tamaño ordenados por nombre, de atrás a delante.
- Cada parte en su capa: cara, pelo de delante y de detrás, cejas, cuerpo, brazos y, de cada ojo, blanco, iris, pestañas y ojo cerrado.
- La boca, dos veces: cerrada y abierta. La lengua, aparte.
- Con lo de detrás también pintado: la cara sigue debajo del flequillo.
- Los nombres de las capas pueden ir en español, inglés, japonés o chino.
- Los dos ojos, cejas, orejas o brazos pueden ir en una sola capa: se separan solos.

`ejemplos/chibi.psd` sirve de modelo.

## Estado

Es una versión de prueba: guarda una copia de tu dibujo original. La cámara sirve para probar el personaje; para sacarlo en OBS está VRM Tracker.

Licencias de las librerías: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)
