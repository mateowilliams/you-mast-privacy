---
title: Política de privacidad de you-mast
description: Qué guarda y qué envía la extensión you-mast
lang: es
---

[English](./)

# Política de privacidad de you-mast

Vale para la versión 0.2.7.

you-mast es una extensión del navegador que cambia las recomendaciones de YouTube por una tanda limitada para cada día. Esta página dice qué guarda, qué envía y a quién.

La opción de cargar una clave de la API de YouTube, que nombran algunas filas de abajo, **no está en la versión de la Chrome Web Store**: existe solo en las copias que se instalan desde el repositorio del proyecto.

**En resumen:** lo que mirás y lo que buscás queda en tu navegador. El proyecto no tiene servidor y no recibe nada. No hay cuentas, ni publicidad, ni estadísticas de uso.

## Qué se guarda en tu navegador

| Dato | Para qué |
|---|---|
| Temas, idiomas, reglas y ajustes | elegir tus videos |
| Qué se te mostró, qué abriste, por cuánto tiempo, y tus respuestas y acciones (me gusta, no me gusta, "No me interesa", "Ver más tarde", los botones de la extensión) | no repetir y aprender qué búsquedas te sirven |
| **El texto que escribís en el buscador de YouTube, unido a los videos que abrís desde ahí** | ofrecerte, como pregunta, una búsqueda que repetís |
| Minutos de videos y Shorts por día, y el límite que pusiste | el contador y el límite |
| Videos que encontraron las búsquedas: título, canal, duración, visitas, descripción | de ahí sale la tanda diaria |
| Canales: nombre, dirección de la imagen, suscriptores, descripción y, si lo permitiste, a cuáles estás suscripto | sugerir canales y saber de qué tema son |
| Tu clave de la API de YouTube, solo si cargás una | hacer pedidos con ella |

Este registro es un retrato detallado de lo que mirás. Cualquiera que pueda usar tu perfil del navegador puede leerlo.

La extensión no lee ni guarda cookies. Tampoco guarda el nombre de tu cuenta de YouTube, tu correo, tu dirección IP ni páginas completas de YouTube.

## Tu sesión de YouTube

Las búsquedas y la lectura de páginas de canales se hacen **sin tu sesión**: YouTube no recibe tu cuenta con ellas.

**Hay una excepción: la lista de canales a los que estás suscripto.**

- Se lee solo cuando apretás el botón, en la bienvenida o en las opciones.
- Usa la sesión de YouTube abierta en el navegador, así que YouTube puede ver que el pedido viene de tu cuenta.
- De cada canal se guarda solo esto: identificador, nombre, usuario, dirección de la imagen, cantidad de suscriptores y descripción corta.
- Se lee solo la primera página de la lista. Entran unos cientos de canales; una lista más larga se lee en parte.
- El navegador manda tu sesión con ese pedido, igual que cuando abrís la página. La extensión no ve tu contraseña ni tus cookies.
- **La lista no sale de tu navegador.**

La extensión nunca lee tu historial, tus me gusta, tus listas ni los datos de tu cuenta.

## Qué sale de tu navegador

| Se envía a | Qué | Cuándo |
|---|---|---|
| `www.youtube.com` | el texto de las búsquedas de tus temas; pedidos de páginas de canales y datos de videos | todos los días, 150 pedidos como máximo de fábrica |
| `suggestqueries.google.com` | los nombres de tus temas, o aquello sobre lo que pedís ideas | todos los días, y cuando pedís sugerencias |
| `i.ytimg.com`, `yt3.ggpht.com`, `yt3.googleusercontent.com` | pedidos de miniaturas e imágenes de canales | cuando las muestran las páginas de la extensión |
| `www.googleapis.com` | identificadores de videos y canales, y tu clave | solo si cargaste una clave y activaste la API |

Si aceptás una sugerencia basada en algo que buscaste, ese texto pasa a ser una de las búsquedas de la extensión y se envía a YouTube como las demás.

Como en cualquier pedido web, esos servicios ven tu dirección IP. Son de Google y se rigen por [su política de privacidad](https://policies.google.com/privacy).

No se envía nada a los autores de la extensión ni a nadie más, y no se vende ni se comparte nada.

## Cómo se usan los datos

Los datos que maneja you-mast se usan solo para armar y mejorar tu tanda diaria y para contar tu tiempo. No se venden, no se pasan a nadie para otros fines, no se usan para publicidad ni para créditos, y ninguna persona los lee.

El uso de la información recibida de las API de Google cumple con la [política de datos de usuario de la Chrome Web Store](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), incluidos los requisitos de uso limitado.

## Cuánto tiempo se guarda

- Los resultados completos de las búsquedas se borran a los 90 días.
- Los videos que ya no sirven se reducen a su identificador a los seis meses, más o menos.
- El registro de lo que miraste se comprime mes a mes y **no** se borra solo.
- Los datos que vienen de la API de YouTube no se borran por antigüedad.

## Cómo borrarlo o llevártelo

- **Borrar todo:** quitá la extensión del navegador. Queda una cosa afuera: la copia de la última tanda (títulos y canales de ese día) que youtube.com necesita para mostrarla. Está en los datos del sitio youtube.com y se va cuando los borrás, lo que además cierra tu sesión. Los archivos que exportaste los borrás vos.
- **Llevártelo:** Opciones → **Opciones avanzadas** → **Datos** → **Exportar**. El archivo tiene lo que buscaste y miraste, así que guardalo en un lugar privado. No incluye la clave de la API.
- **Borrar la clave de la API:** Opciones → **Opciones avanzadas** → **API de YouTube** → **Borrar clave**. Con eso se quita también el permiso para contactar a `www.googleapis.com`.

## Permisos

| Permiso | Para qué |
|---|---|
| `www.youtube.com` | cambiar las recomendaciones, hacer las búsquedas y leer tus suscripciones si lo pedís |
| `suggestqueries.google.com` | sugerencias de búsqueda para tus temas |
| `www.googleapis.com` (opcional) | la API de YouTube, solo con tu clave |
| `storage`, `unlimitedStorage` | guardar en el navegador lo que se describe arriba |
| `alarms` | empezar el día a las 04:00 y retomar una búsqueda cortada |
| `offscreen` | correr el modelo de lenguaje, que viene incluido |
| `declarativeNetRequestWithHostAccess` | quitar la cabecera `Origin` de los pedidos propios de la extensión a YouTube. Los pedidos de tus pestañas no se tocan |

La extensión no descarga código: está todo en el paquete.

## Contacto

Preguntas sobre privacidad: [mmgjeko@gmail.com](mailto:mmgjeko@gmail.com)

## Cambios

Si una versión nueva guarda o envía algo distinto, esta página lo va a decir, con la versión desde la que vale.
