<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.de.md">Deutsch</a> · <strong>Español</strong> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  Gestionen juntos un cibercafé en <strong>Internet Cafe Simulator 2</strong> con una caja compartida.<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0"><strong>1.0 Public Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip"><img width="31%" src="../.github/assets/download-es.svg" alt="Descargar ICS2_Multiplayer_1.0.zip"></a>
  <a href="#instalación-y-conexión"><img width="31%" src="../.github/assets/play-es.svg" alt="Cómo jugar"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#funciones">Funciones</a> · <a href="#controles">Controles</a> · <a href="#partidas-guardadas">Partidas guardadas</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Informar de un error</a> · <a href="RELEASE_NOTES.md">Notas de 1.0</a>
</p>

> [!IMPORTANT]
> **1.0.0 · UDP 27880** — Usad la misma versión en ambos equipos. Haced una copia de seguridad y empezad en una ranura vacía. Los controles del anfitrión pueden bloquearse al volver a entrar después de dormir. El menú del mod está en ruso.

## Instalación y conexión

[Descargar · **ICS2_Multiplayer_1.0.zip**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip)

1. Ambos jugadores necesitan Internet Cafe Simulator 2 para Windows (Steam), BepInEx 5 y la misma compilación del mod. Cierra el juego, haz una copia de las partidas cooperativas y retira la DLL anterior de plugins.
2. Extrae la carpeta BepInEx del archivo del mod en `windows_content`, junto a `Internet Cafe Simulator 2.exe`. Si recibes la DLL suelta, colócala en `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. Conserva solo una copia.
3. **Anfitrión:** abre «Сетевая игра» (Multijugador) → «Создать комнату» (Crear sala). Selecciona ranura, personaje, apodo, puerto y, opcionalmente, contraseña, PvP y colisiones. Pulsa «Открыть комнату» (Abrir sala) y termina la configuración del mundo.
4. **Invitado:** «Сетевая игра» → «Подключиться» (Conectar). Introduce la IPv4 del anfitrión, el mismo puerto y la contraseña si existe. Elige personaje y pulsa «Войти в кафе хоста» (Entrar en el café del anfitrión). No debes cargar tu propio café.
5. Antes de salir, deja los objetos que lleves, dormid juntos y espera a que termine el cambio de día y el guardado.

**Red:** puerto predeterminado `27880/UDP`. Usa la IPv4 local del anfitrión en LAN o la de su red virtual compartida mediante Porthole. `127.0.0.1` solo sirve entre dos procesos del mismo PC. El mod no configura Porthole ni cifra el tráfico. Utiliza una red de confianza y no expongas el puerto a internet público.

## Funciones

1.0 incluye lógica de red para las siguientes mecánicas. Algunas acciones solo las ejecuta el anfitrión; no se han validado todos los escenarios.

### Sala y jugadores
- Conexión directa, puerto configurable, contraseña opcional, comprobación del protocolo, indicadores de conexión, latencia y número de jugadores; aviso de desconexión y un intento automático tras agotar el tiempo de espera.
- Mundo controlado por el anfitrión, copia temporal en memoria para el invitado. Salida de ambos y vuelta al menú al cerrar la sala; pausa compartida del anfitrión, menú del invitado sin pausar el mundo.
- Apodos y 12 personajes con vista previa 3D, selección guardada y cambio de modelo en partida. Mirada, movimiento, agacharse, golpes, gestos, objetos sostenidos y posición en ascensor; nombre oculto tras obstáculos.
- Colisiones y daño amistoso (PvP) opcionales; salud individual, reacción a golpes, nocaut, recuperación e interacción con NPC.
- Sueño compartido con indicador de preparación; ambos aceptan antes de avanzar el día.

### Café, caja y clientes
- Saldo común, compras e ingresos con confirmación del anfitrión e identificadores para evitar duplicar solicitudes compatibles.
- Apertura/cierre del café, cartel, puerta de garaje, luces y panel eléctrico.
- Solicitudes de PC, duración, prórrogas, aprobación/rechazo, asignación y ocupación del puesto.
- Pagos, notificaciones, propinas, estado y temporizador de quienes se marchan sin pagar; reseñas y valoraciones.
- Pedidos de juegos, aceptación/cancelación, tiempo de espera, entrega del disco correcto y pago; pedidos de comida, preparación, servicio y cobro.

### Muebles, equipos y compras
- Recoger, transportar, lanzar y colocar objetos; posición, rotación, objetos en mano y restauración al entrar.
- Mesas, sillas, monitores, torres, teclados, ratones, televisores, consolas y mandos, con sus vínculos al puesto.
- Máquinas Catch Up: validación de ejemplares por el anfitrión, posición fija tras instalarlas, conciliación al entrar y servicio interrumpido sin electricidad.
- Tiendas físicas y de segunda mano, stock compartido, cambios de catálogo; Zamazor: carrito, confirmación, cola de entrega, cajas y desembalaje.
- Máquinas de bebidas y aperitivos, compra de equipo de minería según desbloqueos; identificadores del café y de objetos guardados.

### Gestión, progreso y personal
- PC de administración, estado de ventanas, descarga de aplicaciones, compra de juegos, tarifas; antivirus, eliminación de virus, Premium y aceptación automática de solicitudes.
- Dos sistemas de progreso: 28 nodos del árbol y 5 habilidades mejorables detectados en la versión de prueba. Puntos, desbloqueos y niveles; validación de compra por el anfitrión.
- Mejoras, decoración y color LED; contratación, despidos, estado y días de trabajo del personal.
- Segundo café, cabinas adicionales y mejoras, iluminación y gerente.
- Minería dentro del juego, equipos, tarjetas gráficas y alimentación; reproductor musical con pista, repetición y modo aleatorio.

### Ciudad, vida cotidiana y misiones
- Multitud gestionada por anfitrión: aparición, movimiento, orientación, animaciones, salud y acciones; suavizado, coordenadas alternativas con retraso y recuperación de rutas a puestos.
- Gatos, perros y camello; ladrón, robo de equipo, atacante con explosivos, explosiones, incendios y extinción.
- Hora, cambio de día, clima y temperatura; lluvia según si cada jugador está bajo techo.
- Puertas, puerta de casa tras nocaut, ascensor, plantas y puertas; sonidos por distancia de ciertas fuentes (PC, puertas, ventilador, aire acondicionado, animales y NPC).
- Suciedad, limpieza, olor y aerosol; aire acondicionado manual y automático, ventilador y temperatura.
- Puertas de cocina, horno y pizza, pan y tostadora, cafetera, jarra y llenado de tazas.
- Mejoras de casa, comida en nevera y estados familiares (trabajo, dinero y humor de la esposa); tutorial, algunas misiones urbanas, etapas y marcadores.

### Minijuegos
- Blackjack: crupier compartido, manos y decisiones separadas, apuestas de la caja común, resultado calculado por el anfitrión.
- Carreras de caballos: carrera y ganador comunes; $100 de moneda del juego por pulsación, límite compartido de $1.000 por caballo, pago por el anfitrión.
- Tragaperras del club: rodillos y ocupación; no se han verificado todos los pagos. Todas las apuestas son moneda del juego.

## Controles

**E:** acción contextual (comprar, cobrar, servir, entregar disco, apostar). **Esc:** menú normal, pausa común disponible al anfitrión. **F8:** panel cooperativo: rol, conexión, latencia, dinero, NPC, ascensor, pedidos y muebles; responder solicitudes de PC, cambiar personaje o modelo, guardar informe y salir.

## Partidas guardadas

Tres ranuras multijugador independientes en el equipo del anfitrión. Es posible empezar de cero, abrir un mundo existente o importar una copia independiente de la partida individual. Para la primera prueba utiliza una ranura vacía.

```text
%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer\
```

Archivos `coop-1.save` a `coop-3.save`. Abrir una ranura ocupada actualiza `.save.bak`; borrarla antes de abrir sala conserva `.deleted-….bak`. Para restaurar, cierra el juego, aparta el archivo actual y copia el respaldo como `coop-N.save`. No sobrescribas `save-data.save`. Si retrocedes de versión, ambos deben usar la misma DLL anterior y el anfitrión restaurar su copia de seguridad si es necesario.

## Pruebas y límites

Las notas del proyecto indican pruebas con dos procesos en un PC: compra simultánea del último ratón → un artículo y un débito de $152; cuatro Catch Up reaparecieron en sus lugares; al cortar la luz se bloquearon nuevas sesiones; tras dormir y reiniciar coincidieron día, dinero y 35 objetos; después coincidieron 37 objetos, $14.736 y 125 entradas de stock; tras 19 s de desconexión simulada el invitado volvió; carrera con final forzado → un único pago; cierre de sala → menú con cursor libre. Se usó E en compras y código de pruebas en la mayoría de los demás escenarios.

Pendientes: sesiones largas con Porthole, retrasos, caída al transportar objetos, NPC/animales distantes, desembalaje manual de máquinas idénticas, final natural de carrera, puerta de casa tras nocaut, animaciones y audio. No se conoce el vínculo de errores de iluminación/descarga de Unity con el mod. Sin emparejamiento Steam, salas de cuatro ni modo competitivo.

## Ayuda y errores

Si no aparece el menú, comprueba BepInEx y la ruta de la DLL. Si falla la conexión, verifica versión, IPv4, puerto, contraseña y red compartida. En [Issues](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) indica versión, roles, red, día, pasos y resultado en ambos jugadores. Antes de reiniciar guarda ambos `BepInEx/LogOutput.log` y el informe F8 `BepInEx/ICS2Coop_RuntimeDump.txt`. Elimina datos personales, direcciones y contraseñas.

Mod comunitario no oficial desarrollado con ayuda de IA (vibe coding). Requiere el juego original y no incluye sus archivos.

## Desarrolladores

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)
