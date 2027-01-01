# ScriptedTools (Fabric) — Releases Oficiales

**ScriptedTools** es un mod todo-en-uno para **Minecraft Fabric** diseñado específicamente para **grabar y dirigir videos guionizados, eventos y series SMP** (estilo *Unstable SMP*, *Wisp SMP*, roles cinemáticos, torneos y rodajes con múltiples participantes).

Integra en un solo paquete herramientas de dirección de escena, armas orbitales cinematográficas, disfraces compatibles con **Flashback Mod**, protección contra muertes accidentales, gestión de sesiones de grabación, edición de inventarios/aldeanos/equipos, vanish real y un panel de control visual nativo.

> Este repositorio es únicamente para distribución de **Releases** y documentación. El código fuente no se publica aquí.

---

## Descargas y versiones soportadas

Descarga el archivo `.jar` correspondiente a tu versión desde la pestaña [**Releases**](https://github.com/Balamalt/scriptedtools-releases/releases):

| Minecraft | Fabric Loader | Fabric API | Java | Notas |
| --- | --- | --- | --- | --- |
| `1.21.11` | `>= 0.20.1` | `0.141.7+1.21.11` | `21+` | Compatible con otros mods mediante MixinExtras (`@WrapWithCondition` / `@WrapOperation`, sin `@Redirect`). |
| `26.2` | `>= 0.20.1` | `0.161.0+26.2` | `25+` | Compilación para Minecraft 26.2. |
| `26.3` | `>= 0.20.1` | `0.166.2+26.3` | `25+` | Compilación adaptada a Minecraft 26.3. |

---

## Instalación (Server-Side + Cliente Opcional)

ScriptedTools funciona bajo un modelo **server-side con UI enriquecida opcional en cliente**:

- **Servidor:** instala el `.jar` correspondiente en la carpeta `mods/` del servidor Fabric.
- **Director / quien usa el menú visual:** instala el mismo `.jar` en su cliente Fabric para abrir las interfaces Ore UI (`/st`, `/scriptedtools`, `/kits`, `/steam`, `/orbital`) y aprovechar la sincronización en caliente compatible con **Flashback Mod**.
- **Jugadores / actores (sin mod instalado):** **no necesitan instalar ScriptedTools** para entrar ni para participar. Pueden conectarse en Minecraft vanilla y seguirán viendo (e incluso viéndose a sí mismos en Tab y F5) los cambios de **skin**, **nickname**, equipos, vanish, freeze, half-heart, bordes falsos, armas orbitales, cuernos, kits, rollbacks y aldeanos.
- **Respaldo automático sin mod:** si un administrador sin el mod en su cliente ejecuta `/st`, `/scriptedtools`, `/orbital`, `/kits` o `/disguise`, el servidor le abre automáticamente los menús vanilla de cofre (`ChestMenu`) en lugar de enviar paquetes custom.

---

## Todas las funciones

### 1. Panel de Control Visual (`/scriptedtools` o `/st`)
- Interfaz gráfica nativa estilo Minecraft Ore UI sin pausar el juego.
- Navegación por categorías: controles rápidos en vivo (PvP, Chat Global, Half-Heart, Death-Kick, Modo Grabación, Vanish, Idioma), gestor de Orbitales y Horns, apartado independiente de **Nicks/Skins**, Sesiones de Grabación, Sonidos/Acciones de Muerte, Equipos, Kits, Warps, Rollbacks y Bloqueo de Servidor/Comandos.

### 2. Armas Orbitales (`/orbital`) y Cuernos (`/horn`)
Diseñado para escenas de acción, traiciones, trampas o cinemáticas con proyectiles controlados:
- **16 tipos orbitales**: `nuke` (`bomba`), `stab`, `wolf` (`dogs`), `stasis_rod`, `stasis_totem`, `wither`, `railgun`, `arrow_stab`, `arrow_volley`, `lightning`, `pearl`, `pearl_burst`, `pearl_cannon`, `void_hook`, `command`, `darkness`.
- **Cañas discretas**: las cañas orbitales se entregan con apariencia limpia de ítem renombrado en yunque (sin colores, lore ni brillo de encantamiento) para no romper la inmersión en cámara.
- **Presets (`/orbital <rod> [preset]`)**: `default`, `minecart`, `instant`, `unlimited`, `multi`, `mega`, `reelin`, `visual`, `lethal`.
- **Física y rendimiento en rodajes**:
  - Cola de TNT sin tirones (`maxTntPerTick`), minecarts de TNT con detonación al aterrizar (`blowOnLanding`) y limpieza automática de TNT/calaveras Wither atascadas.
  - Disparos múltiples con retraso (`shotsPerUse`, `secondsBetweenShots`), usos configurables, activación al recoger el anzuelo (`reelin`), velocidad de calaveras Wither, daño de rayos e interruptor de `blockDrops`.
- **Cuernos de Cabra (`/horn`)**:
  - `/horn loud`: vuelve audible el cuerno en toda la dimensión.
  - `/horn tp <selector>`: atrae jugadores al soplar el cuerno.
  - `/horn command [player] <comando>`: ejecuta comandos al soplar el cuerno.
  - `/horn orbital <tipo> [preset]`: dispara cualquier orbital desde un cuerno de cabra.
  - `/horn clear`: limpia vínculos del cuerno.

### 3. Disfraces, Nicks y Skins (`/disguise`, `/nick`, `/unnick`)
- **Apartado separado de Nicks y Skins**: permite cambiar solo el **nickname**, solo la **skin**, o ambos a la vez por jugador objetivo.
- **Fuentes de identidad**:
  - Usuarios y skins reales desde los servicios oficiales de **Mojang**.
  - Pool interno de **5,000 UUIDs** para `/nick random`.
  - Lista curada de nombres estándar (`/nick standard`) con nombres y skins predefinidos.
- **Compatible con Flashback Mod**: sincronización en caliente del perfil y caché cliente sin depender de recargas completas de mundo que rompan la skin en replays.
- **Funciona en jugadores sin mod**: refresca Tab, nametags, equipos y vista propia (F5) en clientes vanilla sin requerir el mod en el jugador disfrazado.
- **Utilidades extra**: `/nick @a <nombre>`, `/nick options show_self` (ver o no tu propio disfraz), `/nick refresh`, `/undisguise` / `/unnick` y filtro de nombres (`blocked-names.txt` y `allowed-names.txt`).

### 4. Half-Heart / Anti-Death y Combate PvP
- **`/halfheart` y `/antideath`**: protege al jugador a medio corazón frente a daño letal sin mostrar texto molesto encima de la hotbar durante la grabación.
  - La absorción de manzana dorada absorbe golpes antes de activar la protección.
  - Respaldo automático si otro mod/plugin bloquea la activación de un tótem.
  - Configuración completa mediante `/halfheart config` (`minhealth`, `regen on|off [to] [speed]`, `totem`).
- **`/pvp`**:
  - `/pvp <on|off|toggle>` sincronizado con `GameRules.PVP`.
  - `/pvp allow <add|remove|list|ops|clear>`: permite peleas guionizadas entre jugadores concretos mientras el PvP global sigue desactivado.
  - Reproduce sonido de bloqueo de escudo (`SHIELD_BLOCK`) al golpear escudos levantados con PvP OFF.

### 5. Acciones al Morir y Mensajes (`/ondeath`, `/deathkick`, `/deathaction`)
- **Modos `/ondeath`**: `spectate`, `kick`, `spawn`, `none` y `custom`, además de `/ondeath clearbans`. Si un jugador se desconecta estando muerto, reaparece correctamente en `/spawn` al volver.
- **Mensajes y sonidos**:
  - `/deathmsgradius <radio|off>`: limita mensajes de muerte y salida por distancia.
  - `/togglequitmessages <on|off|deaths>`: oculta salidas o muestra únicamente las causadas por muerte.
  - Sonidos de muerte con volumen (`0.0–10.0`), capa `bass`, eco `reverb`, rayo visual sin fuego y ban temporal de seguridad (`/deathkick`, `/deathaction`).
  - Pantallas de expulsión localizadas en el idioma del jugador expulsado.

### 6. Sesiones de Grabación, Congelado, Spawn y Bloqueos
- **Recording Session (`/record` / `/recsession`)**:
  - Control de sesión con límite de jugadores (`/recsession open [limit]`, `/recsession close`, `/recsession limit <n>`), teleport al punto de inicio (`/recsession spawnhere`), expulsión de no-OPs al finalizar (`/recsession kickafter`) y bloqueo tras cierre (`/recsession lockafter`).
  - Supresión configurable de chat global, logros, mensajes de entrada/salida/muerte y sin texto sobre la hotbar.
- **Freeze (`/freeze`, `/unfreeze`)**:
  - `/freeze` no descongela accidentalmente; se usa `/unfreeze <target|all>`.
  - `/freeze @a` omite OPs salvo que se indique explícitamente.
  - Overlay visual de hielo en pantalla (`/freeze overlay <on|off>`) sin daño por congelamiento, y títulos configurables (`/freeze title <título|subtítulo>`).
- **Spawn de grabación (`/setspawn`, `/spawn`)**:
  - `/setspawn clear`: limpia inventario, armadura, offhand, cursor y Ender Chest de no-OPs al entrar.
  - `/setspawn frozen`: congela automáticamente a los jugadores al entrar.
- **Seguridad del servidor**:
  - `/serverlock` (`/slock`): cierre/whitelist estricta del servidor durante grabaciones.
  - `/dimlock` (`/dimensionlock`): bloqueo selectivo de dimensiones (Nether, End, etc.) y evacuación automática.
  - `/cb` (`/cmdblock`, `/commandblocker`): `/cb block <comando>` desactiva comandos o subcomandos para todos (OPs incluidos, consola exenta) y los oculta del autocompletado.
  - **Ban Stick y Kick Stick (`/banstick`, `/kickstick`)**: expulsan o banean silenciosamente al golpear jugadores sin romper bloques al hacer clic.

### 7. Vanish Real (`/vanish`, `/v`, `/hidetab`)
- Ocultación completa en mundo, partículas de caída, sonidos, pickup de ítems y avisos de conexión/desconexión, o solo ocultación en el TabList (`/hidetab`).
- Preserva correctamente el diseño de carteles y estandartes colocados estando en Vanish.

### 8. Inventarios, Rollback, Kits y Warps
- **Inventory Rollback (`/snapshot`, `/rollback`)**: capturas automáticas o manuales con navegador GUI y previsualización que incluyen inventario, armadura, XP, salud y **27 slots del Ender Chest**.
- **InvSee, EnderSee y Offline TP (`/invsee`, `/endersee`, `/otp`)**: inspección y edición en vivo u **offline** leyendo/escribiendo `playerdata/<uuid>.dat` (inventario, equipamiento y posición).
- **Kits (`/kit`, `/kits`, `/createkit`, `/deletekit`)**:
  - Serializa ítems con todos sus Data Components y experiencia.
  - Usa automáticamente el ítem del slot `0` como ícono del kit y guarda la cabeza y nombre del creador.
  - Reemplaza espacios en nombres por `_`, soporta `/kit create <nombre>` precargado y limpia el cursor y la cuadrícula de crafteo 2×2 al reclamarlo.
- **Warps (`/setwarp`, `/delwarp`, `/warp`, `/warps`)**: permisos por warp (`allops`/`alleveryone`) y ajuste vertical solo si el punto destino tiene bloques con colisión encima.

### 9. Equipos, Aldeanos, Bordes Falsos y Utilidades
- **Custom Team System (`/steam`, `/customteam`, `/teammaker`)**: GUI visual, colores, prefijos/sufijos, friendly fire, visibilidad de nametags, colisiones, reparto automático (`split`), TP de equipo, glow y mass disguise por equipo.
- **Custom Villager Maker (`/villager`, `/vmaker`)**: GUI con ghost slots para crear y editar aldeanos vanilla invulnerables, silenciosos y sin IA preservando Data Components en cada trade.
- **Fake World Border (`/fakeborder`, `/fborder`)**: bordes visuales por jugador o equipo sin alterar el borde global del mundo.
- **Utilidades de rodaje**: `/heal` (salud + hambre), `/feed`, `/repair <hand|all>`, `/top`, `/totem`, `/pot` (presets y efectos), `/restock`, `/gmc`, `/gms`, `/gma`, `/gmsp`, `/clearchat`, `/durability`, `/hunger` y `/itemmaker <rename|lore|glint|unbreakable>` (mantiene cursiva tipo yunque al renombrar).
- **Selectores, filtros e idiomas (`/se`)**:
  - Selector `[op=true|false]` (ej. `@a[op=false]`) registrado globalmente para comandos vanilla y del mod, además de `team:<nombre>` y compatibilidad con `/execute as`.
  - Filtro de chat y carteles configurable (`blocked-names.txt` y `allowed-names.txt`).
  - Idiomas **Español (`es_es`)**, **Inglés (`en_us`)** y **Francés (`fr_fr`)** editables en `config/scriptedtools/lang/*.yml` con detección automática o selección vía `/se language <código|auto>`.
  - Sistema propio de permisos (`/stperm`) y toggles modulares (`/stfeatures`).
