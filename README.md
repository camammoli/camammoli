![Carlos Ariel Mammoli · Productor agropecuario, desarrollador y radioaficionado LU2MCA · Mendoza, Argentina](assets/portada.svg)

[![Web](https://img.shields.io/badge/web-mammoli.ar-2f6b43?style=for-the-badge)](https://mammoli.ar)
[![MG Digital](https://img.shields.io/badge/MG%20Digital-sitios%20y%20sistemas-1f6feb?style=for-the-badge)](https://mgdigital.com.ar)
[![QRZ](https://img.shields.io/badge/QRZ-LU2MCA-b45309?style=for-the-badge)](https://www.qrz.com/db/LU2MCA)
[![Telegram](https://img.shields.io/badge/Telegram-@Amammoli-229ed9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Amammoli)
[![Codeberg](https://img.shields.io/badge/Codeberg-camammoli-2185d0?style=for-the-badge&logo=codeberg&logoColor=white)](https://codeberg.org/camammoli)

## 👋 Hola, soy Carlos

De día soy **productor agropecuario**: tengo una finca familiar en el piedemonte mendocino (nueces, zapallo, fiori di zucca). De noche **escribo software**, desde los tiempos en que era sysop de The Crypt BBS. Del firmware en ensamblador para PIC a los agentes de IA: cuarenta años cruzando capas.

Casi todo lo que publico nace de un problema real de la finca, de la radio o del trabajo con clientes. Lo hago **simple, sin frameworks pesados y que se pueda autoalojar**: PHP, Python, Bash y SQLite, y cuando hace falta, Docker.

Además atiendo clientes con **[MG Digital](https://mgdigital.com.ar)**: sitios y sistemas a medida.

## 🚀 Para probar ahora

Herramientas web gratuitas, sin cuenta, que podés abrir ya mismo:

| Proyecto y código | Qué podés probar | Tecnologías |
| :--- | :--- | :--- |
| 📻 **[QSLforge](https://github.com/camammoli/qslforge)** | [Subí un log ADIF](https://mammoli.ar/qslforge/) diseñá la tarjeta y descargá todas en un ZIP o mandalas por correo a cada colega. | PHP · GD |
| 🪪 **[Callsign Card](https://github.com/camammoli/callsign-card)** | [Escribí tu indicativo](https://mammoli.ar/callsign-card/): detecta país y provincia y arma patente, ID card y banner. | JavaScript · Canvas |
| 🎁 **[Amigo invisible](https://github.com/camammoli/amigo)** | [Armá el sorteo](https://mammoli.ar/amigo/) y mandá cada resultado por WhatsApp con un toque. | PHP · SQLite |
| 💸 **[Split](https://github.com/camammoli/split)** | [Dividí los gastos del grupo](https://mammoli.ar/split/) con pocas transferencias para saldar todo. | PHP · SQLite |
| 🛒 **[Lista](https://github.com/camammoli/lista)** · 🐄 **[Vaca](https://github.com/camammoli/vaca)** | [Lista de compras compartida](https://mammoli.ar/lista/) y [colecta grupal](https://mammoli.ar/vaca/), por link. | PHP · SQLite · PWA |
| 🎲 **[Sorteo](https://github.com/camammoli/sorteo)** | [Sorteá entre los comentarios de un video de YouTube](https://mammoli.ar/sorteo/), con certificado verificable. | PHP · YouTube API |
| ⏰ **[Relojes](https://github.com/camammoli/relojes)** | [Armá tu tablero](https://mammoli.ar/relojes/) de relojes mundiales, alarmas, timers y cronómetro. | JavaScript vanilla |
| 📊 **[SelfStats](https://github.com/camammoli/selfstats)** | Métricas de tus repos que GitHub borra a los 14 días, más el uso de tus propias herramientas. | PHP · SQLite |
| 📡 **[KeyUp](https://github.com/camammoli/keyup)** | Cliente DMR en el navegador: te conectás a BrandMeister sin hardware. | Docker · Python |

### 🔍 Una decisión de diseño en cada uno

- **Split** · Calcula la deuda neta de cada persona y empareja deudores con acreedores para reducir las transferencias, en vez de repetir cada gasto.
- **Amigo** · El sorteo es un *derangement*: nadie se saca a sí mismo y, cuando es posible, no hay pares mutuos.
- **Sorteo** · Cada resultado queda con un certificado firmado con HMAC que cualquiera puede verificar.
- **Relojes** · Las tarjetas se reordenan con *Pointer Events* y no con arrastrar-y-soltar de HTML5, para que funcione igual de bien en el celular.
- **Starlink Panel** · Todo corre en tu red: sin nube y sin cuenta.

## 🐧 Linux, scripts y servidores

| Repo | Qué es |
|---|---|
| [mis-scripts](https://github.com/camammoli/mis-scripts) | 22 scripts de administración para Debian/Ubuntu y Raspberry Pi: monitoreo, backups, alertas por Telegram, IA en la terminal. |
| [starlink-panel](https://github.com/camammoli/starlink-panel) | Dashboard local para tu Starlink: estado, latencia, obstrucción, mapa de satélites y alertas. |
| [mouse-vertical](https://github.com/camammoli/mouse-vertical) | Configurador de mouse para Linux (X11) con ventana GTK3. Asigná acciones a cada botón. |
| [claves-app](https://github.com/camammoli/claves-app) | Ventana GTK3 para el almacén de contraseñas `pass`, con cuaderno impreso de respaldo. |
| [climabot](https://github.com/camammoli/climabot) | Bot de Telegram del clima, con Open-Meteo y sin API key. |
| [lista_pihole](https://github.com/camammoli/lista_pihole) | Lista de bloqueo para Pi-hole contra publicidad en apps de cámaras e IoT. |
| [git-rundown](https://github.com/camammoli/git-rundown) · [Teclado](https://github.com/camammoli/Teclado) | Estado de muchos repos de un vistazo · detector de layout de teclado en Linux. |
| [iptv](https://github.com/camammoli/iptv) · [Manuales](https://github.com/camammoli/Manuales) | Lista M3U de TV argentina · manuales de programación de distribución libre. |

> 🔁 También estoy en **[Codeberg](https://codeberg.org/camammoli)**, donde espejo `mouse-vertical`, `claves-app`, `gloton` y `andamio` (los publico en los dos lados a la vez). Mi perfil de allá enlaza de vuelta a este.

## 🎮 Juegos en BASIC

Hechos con [QB64-PE](https://www.qb64phoenix.com/), con paquete `.deb` y repositorio APT:
**[Gloton](https://github.com/camammoli/gloton)** (laberinto) y **[Andamio](https://github.com/camammoli/andamio)** (plataformas en una bodega mendocina).

## 🔒 Lo que no está publicado

Proyectos propios que por ahora viven en repositorios privados: un **sistema de gestión multi-tenant** con bots de IA, **Finanzas Mammoli**, el **QSL Manager** para radioaficionados, **CampoLog** (cuaderno de campo digital), un **agente de email y Telegram**, el **vigía de la finca** (cámaras y red avisan por Telegram) y un colector de **datos meteorológicos públicos** de Mendoza.

## 📦 Archivo

**[Radio Argentina](https://github.com/camammoli/radio)** (2021–2026): directorio de 1.554 emisoras. Se cerró el 11/11/2026 por el consumo de un hosting compartido. El código sigue abierto y documentado.

## 🛠️ Herramientas

![PHP](https://img.shields.io/badge/PHP-777bb4?logo=php&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776ab?logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4eaa25?logo=gnubash&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003b57?logo=sqlite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479a1?logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ed?logo=docker&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-a22846?logo=raspberrypi&logoColor=white) ![Home Assistant](https://img.shields.io/badge/Home%20Assistant-18bcf2?logo=homeassistant&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram%20Bot%20API-229ed9?logo=telegram&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude%20API-d97757)

## 🤝 Cómo trabajo

Empiezo por entender la tarea real de la persona que va a usar el sistema. Prefiero pocas piezas, datos en SQLite o MySQL, copias de seguridad probadas y una página principal que explique qué es, cómo probarlo y cómo está hecho. Cada proyecto lleva su `NOTAS_DESARROLLO.md` con el historial.

📩 **¿Hablamos?** Escribime por [Telegram](https://t.me/Amammoli), por [mammoli.ar](https://mammoli.ar) o a [cmammoli@gmail.com](mailto:cmammoli@gmail.com). Para trabajos a medida: [MG Digital](https://mgdigital.com.ar).

[![Archivado en Software Heritage](https://archive.softwareheritage.org/badge/origin/https://github.com/camammoli/camammoli/)](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/camammoli/camammoli)
