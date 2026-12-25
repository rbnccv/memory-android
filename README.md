# Memory

[![Android](https://img.shields.io/badge/Android-26%2B-3DDC84?logo=android&logoColor=white)](#descargar)
[![Versión](https://img.shields.io/badge/versión-0.12.3-121310)](#descargar)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-rbnccv-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/rbnccv)

Entrenador de memoria de corto plazo para Android. Memoriza la posición de las cartas, deja que se oculten y tócalas en orden lo más rápido que puedas: **la velocidad es la métrica central**.

La dificultad se adapta sola tras cada ronda, así que siempre retomas la partida en tu último nivel. Sin cuentas, sin anuncios y sin conexión para jugar.

## Descargar

La última versión está en [GitHub Releases](https://github.com/rbnccv/memory-android/releases/latest) como APK firmado para instalación directa en Android 8.0 o superior. Junto al APK se publica su SHA-256 para verificar la descarga.

## Apoyar el proyecto

Memory es un proyecto independiente. Si te gusta, puedes invitarme a un café en [Ko-fi](https://ko-fi.com/rbnccv): es opcional y no desbloquea nada en la app.

## Capturas

| | |
| --- | --- |
| <img src="docs/screenshots/app/01-home.png" width="240" alt="Pantalla de inicio en el nivel 4"> | <img src="docs/screenshots/app/02-learning.png" width="240" alt="Fase de aprendizaje con las cartas visibles"> |
| Inicio — nivel 04, un toque para jugar | Aprendizaje — memoriza posiciones y orden |
| <img src="docs/screenshots/app/03-recall.png" width="240" alt="Fase de recuerdo con las cartas ocultas"> | <img src="docs/screenshots/app/04-result.png" width="240" alt="Resumen de la ronda completada"> |
| Recuerdo — cartas ocultas, toca en orden | Resultado — tiempos y siguiente nivel |
| <img src="docs/screenshots/app/05-progress.png" width="240" alt="Pantalla de progreso con estadísticas"> | |
| Progreso — marcas por nivel, racha y evolución | |

## Cómo se juega

### Modo Normal (4–18 cartas)

1. **Aprendizaje:** las cartas se muestran numeradas (o con letras A–R) durante unos segundos, según el nivel.
2. **Recuerdo:** se ocultan a la vez y un cronómetro empieza a contar sin mostrarse.
3. Toca las cartas en orden ascendente. Tocar la primera durante el aprendizaje también la oculta y cuenta como primer acierto.

- **Victoria:** subes de nivel.
- **Fallo:** bajas un nivel.
- Tu récord principal es el **tiempo de recuerdo por nivel**: cuanto menor, mejor.

### Retos opcionales

Variantes para poner a prueba tu memoria de otra forma. No cambian tu nivel Normal y guardan su propia marca.

| Reto | Se desbloquea en | Qué cambia |
| --- | --- | --- |
| **Inverso** | Nivel 5 | El orden es del número más alto al más bajo. |
| **Alternos** | Nivel 6 | El orden se muestra al aprender y se oculta al recordar. |
| **A ciegas** | Nivel 8 | Igual que Normal, con contador de aciertos sobre el total. |
| **Relámpago** | Nivel 10 | Menos tiempo para memorizar (2/3 del habitual). |
| **Señuelos** | Nivel 12 | Hay cartas señuelo entre las que tocar: si tocas una, pierdes. |

### Reto del día, racha y tema Elite

- **Reto del día:** un único intento diario, con variante y nivel sorpresa cada día.
- **Racha:** días consecutivos jugando al menos una ronda.
- **Tema Elite:** al llegar al nivel 15 desbloqueas un tema dorado (apagable en Ajustes). El nivel 18 es el objetivo final.

## Características

- **Un toque para jugar:** tu nivel, tu récord y tu racha, siempre a mano.
- **Progreso con gráfico:** evolución de tus tiempos y mejores marcas por nivel.
- **Números o letras:** elige el contenido de las cartas en Ajustes.
- **Claro u oscuro:** sigue el tema de tu teléfono o elige el tuyo.
- **Sonido opcional** incluido, sin descargas.
- **Español e inglés.**

## Privacidad

El juego funciona por completo sin conexión. Solo si tú lo activas en Ajustes → Privacidad, la app puede enviar una telemetría opcional de uso (apagada por defecto, con dos interruptores separados: anónima y pseudónima):

- Por HTTPS y sin SDKs de terceros.
- Nunca se recogen nombre, correo, ubicación, contactos ni publicidad.
- **No se conserva tu dirección IP.**

## Licencia

Todos los derechos reservados: código visible solo para consulta y uso personal del APK. Ver [LICENSE](LICENSE).
