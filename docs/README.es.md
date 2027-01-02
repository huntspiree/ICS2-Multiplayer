<p align="center">
  <img src="../.github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <a href="../README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.de.md">Deutsch</a> · <strong>Español</strong> · <a href="README.pt-BR.md">Português (BR)</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> · Hasta 4 jugadores · Una caja compartida<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4"><strong>1.3.4 Preview</strong></a> · Windows x64 / Steam · <a href="https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.3.4/ICS2_Multiplayer_1.3.4.zip"><img width="31%" src="../.github/assets/download-es.svg" alt="Descargar ICS2_Multiplayer_1.3.4.zip"></a>
  <a href="#instalación-y-conexión"><img width="31%" src="../.github/assets/play-es.svg" alt="Cómo jugar"></a>
  <a href="../BOOSTY.md"><img width="31%" src="../.github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#funciones">Funciones</a> · <a href="#controles">Controles</a> · <a href="#partidas-guardadas">Partidas guardadas</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Informar de un error</a> · <a href="RELEASE_1.3.4.md">Notas de 1.3.4</a>
</p>

> [!IMPORTANT]
> Guarda una copia de las partidas y empieza en una ranura vacía.

Proyecto comunitario gratuito y no oficial para hasta cuatro personas. Cada jugador necesita una licencia de Internet Cafe Simulator 2 en Steam, Steam en línea y la misma versión **1.3.4.0**. La interfaz está en ruso.

### 1.3.4 · Public Preview

Juega con hasta tres amigos. Instala tarjetas gráficas, mina BTC en equipo y cambia al precio del anfitrión. Se recuperan las luces, las misiones completadas y las mejoras de las oficinas. El anfitrión valida la venta de equipos que llevas en la mano.

## Instalación y conexión

1. En todos los equipos, abre el juego desde Steam y ciérralo. Extrae [BepInEx 5.4.23.6 para Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) en `windows_content` junto al ejecutable. Abre el menú y cierra el juego.
2. Saca las copias anteriores del complemento de la carpeta de plugins. Combina la carpeta `BepInEx` del ZIP con la del juego. Conserva una sola copia de `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`.
3. Elige **Сетевая игра → Steam**. El anfitrión elige **Создать комнату**, una ranura y una contraseña. **Друзья** limita la sala a amigos de Steam por defecto. Pulsa **Открыть комнату** y copia el código con **Esc → Сетевая игра → Копировать код комнаты**. Envía los datos en privado.
4. El invitado elige **Подключиться**, escribe el código y la contraseña y pulsa **Войти в кафе хоста**. Para aparecer en la lista, el anfitrión elige **Публичная** antes de abrir la sala y escribe un nombre sin la contraseña. El invitado usa **Список комнат Steam → Обновить**, introduce la contraseña y pulsa **Войти**.
5. Para UDP / Porthole todos cambian de modo manualmente y usan la IPv4 del anfitrión en la misma red de confianza y el puerto UDP 27880. El tráfico UDP no se cifra. F8 también abre el panel.

## Funciones

1.3.4 incluye lógica de red para las siguientes mecánicas. Algunas acciones solo las ejecuta el anfitrión; no se han validado todos los escenarios.

### Sala y jugadores
- **UDP** · Conexión directa, puerto configurable, contraseña opcional, comprobación del protocolo, indicadores de conexión, latencia y número de jugadores; aviso de desconexión y un intento automático tras agotar el tiempo de espera.
- Mundo controlado por el anfitrión, copia temporal en memoria para el invitado. Salida de todos y vuelta al menú al cerrar la sala; pausa compartida del anfitrión, menú del invitado sin pausar el mundo.
- Apodos y personajes con vista previa 3D, selección guardada y cambio de modelo en partida. Mirada, movimiento, agacharse, golpes, gestos, objetos sostenidos y posición en ascensor; nombre oculto tras obstáculos.
- Colisiones y daño amistoso (PvP) opcionales; salud individual, reacción a golpes, nocaut, recuperación e interacción con NPC.
- Sueño compartido con indicador de preparación; todos aceptan antes de avanzar el día.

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

Archivos `coop-1.save` a `coop-3.save`. Abrir una ranura ocupada actualiza `.save.bak`; borrarla antes de abrir sala conserva `.deleted-….bak`. Para restaurar, cierra el juego, aparta el archivo actual y copia el respaldo como `coop-N.save`. No sobrescribas `save-data.save`. Si retrocedes de versión, todos deben usar la misma DLL anterior y el anfitrión restaurar su copia de seguridad si es necesario.

## Pruebas y límites

Falta probar Steam en cuatro equipos. La nueva validación no cubre las ventas desde la mochila. El anfitrión guarda el mundo y no puede transferir su rol.

## Desarrolladores

[@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev) · [Boosty](../BOOSTY.md)

[v1.3.4](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.3.4) · [v1.2](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.2) · [v1.1](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1) · [v1.0](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)
