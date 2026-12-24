<div align="center">

# Hola, soy Ángel Sánchez 👋

### Ingeniero de Software IT/OT · Full-Stack · IA aplicada (LLM local, RAG, agentes) · IoT/LoRaWAN · Automatización con n8n

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1200&color=00B4D8&center=true&vCenter=true&width=640&lines=Del+sensor+en+campo+al+dato+%C3%BAtil+en+pantalla;FastAPI+%C2%B7+React+%C2%B7+PostgreSQL+%C2%B7+Docker;Agentes+de+IA%2C+RAG+y+evals+100%25+en+local;20+a%C3%B1os+de+automatizaci%C3%B3n+industrial+(PLC+%2F+HMI)" alt="Full-Stack · IoT · IA local" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tecnoplc/)
[![Portfolio](https://img.shields.io/badge/Portfolio-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://angelsandev.github.io/portfolio)
[![TecnoPLC](https://img.shields.io/badge/TecnoPLC.com-F28C28?style=for-the-badge&logo=wordpress&logoColor=white)](https://www.tecnoplc.com)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:geletesan@hotmail.com)

![OT](https://img.shields.io/badge/Automatización_industrial-20_años-009999?style=flat-square&logo=siemens&logoColor=white)
![Releases](https://img.shields.io/badge/Versiones_publicadas-400+-2ea44f?style=flat-square)
![n8n](https://img.shields.io/badge/Workflows_n8n-44-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Decoders](https://img.shields.io/badge/Sensores_LoRaWAN_soportados-137-6f42c1?style=flat-square)

</div>

Llevo **20 años de liderazgo técnico en automatización industrial** (PLC, HMI, SCADA) y hoy lo aplico al software en **VITRIKO**. Construyo la cadena completa del dato: el sensor LoRaWAN, el gateway, la plataforma en tiempo real, el ERP interno, las automatizaciones y un asistente de IA que trabaja con todo ello **sin que ningún dato salga del servidor**.

---

## 🧭 El ecosistema que he construido

```mermaid
%%{init: {"theme": "base", "themeVariables": {"lineColor": "#64748b", "edgeLabelBackground": "#38bdf8"}}}%%
flowchart LR
  E("✉️ Gmail · 📄 PDF<br/>🛒 Pedidos web")
  X("🔗 Holded<br/>Telegram · Google")
  subgraph SRV["🖥️ Servidor propio · Docker · GPU · VPN"]
    N("⚙️ n8n<br/>44 workflows")
    C("🗂️ Controlling 2.0<br/>ERP interno")
    V("🤖 Vitri<br/>Agente IA + RAG")
    SN("📊 SmartNetSENSE<br/>IoT en tiempo real")
  end
  S("📡 Sensores LoRaWAN<br/>Milesight · Advantech")
  G("🛰️ Gateway UG56<br/>LoRaWAN Edge Hub")
  E --> N
  N <--> C
  C <--> V
  N <--> X
  C --> X
  S --> G
  G -- MQTT --> SN

  classDef iot fill:#0d9488,stroke:#5eead4,stroke-width:2px,color:#ffffff,rx:12px,ry:12px
  classDef app fill:#4f46e5,stroke:#a5b4fc,stroke-width:2px,color:#ffffff,rx:12px,ry:12px
  classDef ai fill:#7c3aed,stroke:#c4b5fd,stroke-width:2px,color:#ffffff,rx:12px,ry:12px
  classDef auto fill:#db2777,stroke:#f9a8d4,stroke-width:2px,color:#ffffff,rx:12px,ry:12px
  classDef ext fill:#475569,stroke:#cbd5e1,stroke-width:2px,color:#ffffff,rx:12px,ry:12px
  class S,G,SN iot
  class C app
  class V ai
  class N auto
  class E,X ext
  style SRV fill:#0f2a44,stroke:#38bdf8,stroke-width:2px,color:#e0f2fe,rx:16px,ry:16px
```

## 🔒 Proyectos profesionales

> Repositorios privados de uso interno: no hay código ni capturas públicas, pero sí lo que hacen y cómo están hechos.

### 🗂️ Controlling 2.0 — ERP interno con agente de IA local
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178C6?style=flat-square&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Stock por número de serie, ventas, pedidos, tickets, correos y facturas en una sola web, con **Vitri**, un asistente de IA que consulta y actúa sobre los datos.
- **+225 versiones** en producción · backend en **25 dominios** con *vertical slicing*.
- **Agente con 31 herramientas**: un paso previo elige el tema y le pasa solo las herramientas de ese tema, hace SQL de solo lectura sobre vistas seguras y deja las acciones en una ficha que una persona confirma antes de ejecutarse (*human-in-the-loop*).
- **Evals propios contra las alucinaciones**: batería de 23 preguntas × 5 rondas → **115/115**; el paso previo baja de 3,3 s a 2,4 s.
- **RAG sobre manuales técnicos**: Docling (OCR + tablas) → fragmentos con su sección → pgvector + búsqueda híbrida, citando documento y página.

<details>
<summary><b>Más detalle</b></summary>

- **Visión**: alta de equipos con una foto de la etiqueta (zxing-cpp lee los códigos y un modelo de visión lo que falte), con validación de SN y DevEUI por fabricante.
- **Memoria y "recetas"**: guarda las consultas que funcionaron y las reutiliza buscándolas por significado (embeddings `bge-m3`).
- **Integraciones**: Holded (solo lectura, sincronización programada), SFTP de un distribuidor, Gmail vía n8n, bot de Telegram, Excel/PDF (openpyxl, pdfplumber) y pistola de códigos de barras.
- **Operación**: JWT + PBKDF2, 7 tipos de backup automático con restauración, monitor de GPU con *watchdog* en systemd, migración de un VPS de Hetzner a un servidor on-premise.
</details>

### ⚙️ n8n-workflows — Automatización de oficina con IA
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Ollama](https://img.shields.io/badge/Qwen_local-000000?style=flat-square&logo=ollama&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![Gmail](https://img.shields.io/badge/Gmail_API-EA4335?style=flat-square&logo=gmail&logoColor=white) ![Google Calendar](https://img.shields.io/badge/Google_Calendar-4285F4?style=flat-square&logo=googlecalendar&logoColor=white)

- **44 workflows versionados en Git** (un JSON por workflow, ~90 versiones, deploy por script con mapeo de credenciales).
- **Pedido web o PDF → proforma en Holded → oportunidad en Controlling**, con búsqueda aproximada de clientes y referencias, y extracción con LLM a JSON Schema.
- **Gmail inteligente**: clasifica con la IA local, crea tickets y agenda las llamadas en Google Calendar en el primer hueco libre.
- **Bot de Telegram** con 11 comandos, informes diarios y semanales y búsqueda diaria de licitaciones públicas (PLACSP).
- **Pruebas sin riesgo**: Holded simulado en Python, modo *dry-run*, bloqueo de escritura y un workflow de errores común que lo registra todo en un LOG.

### 📊 SmartNetSENSE — Plataforma IoT/LoRaWAN en tiempo real
![FastAPI](https://img.shields.io/badge/FastAPI_async-009688?style=flat-square&logo=fastapi&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT_·_Mosquitto-660066?style=flat-square&logo=eclipsemosquitto&logoColor=white) ![React](https://img.shields.io/badge/React_+_Tailwind-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_Alembic-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

- Recibe por **MQTT** los datos de gateways Milesight y Robustel y los decodifica con los **decoders JS oficiales del fabricante, ejecutados con QuickJS dentro de Python**.
- **KPIs, gráficas e histórico que se generan solos** según el modelo del sensor, en tiempo real con **WebSockets**.
- **Control remoto (*downlinks*)**: salidas y válvulas, zonas de riego con horarios, depósitos en 3D y alertas por email.
- **Seguridad**: JWT *access* + *refresh* con rotación en cookie httpOnly, Argon2 y roles (RBAC). **Varias instancias** (un cliente por subdominio detrás de Nginx), con imágenes en Docker Hub / GHCR.

### 🛰️ LoRaWAN Edge Hub — IoT dentro del propio gateway
![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white) ![Vue](https://img.shields.io/badge/Dashboard_2.0_·_Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

- *Edge computing*: corre **en el gateway Milesight UG56**, descubre los sensores del Network Server y los muestra solos, sin volver a desplegar.
- **137 modelos de sensor** con los decoders oficiales (git submodule) cargados bajo demanda.
- ***Flows-as-code***: un build propio en Node.js genera los flows de Node-RED a partir de JS y Vue (conexiones entre pestañas, posición de los nodos y reglas de calidad automáticas), con *smoke tests* que se ejecutan sin Node-RED.
- Dashboard pensado primero para el móvil, con tema claro y oscuro, alarmas con avisos por SMS/Email, zonas con plano e histórico exportable a CSV.

---

## 🚀 En qué estoy ahora

- 🗂️ **Controlling 2.0**: sigo ampliándolo cada semana. Ahora quiero que Vitri sepa explicar la propia app y el estado de los backups, n8n y la GPU, y que haga las acciones que todavía le faltan.
- 🤖 **IA agéntica**: agentes que eligen sus herramientas, actúan solo con confirmación humana y se miden con evals repetibles para que nunca inventen cifras.
- 🧠 **Programación con IA y orquestación**: uso Claude Code como un equipo de desarrollo, con *skills* propias, subagentes especializados (QA, seguridad, rendimiento), hooks, MCP y agentes en paralelo en *worktrees* aislados.
- 🌐 **LoRaVerse**: landing muy animada de sensores LoRaWAN con React 19, Motion, GSAP + ScrollTrigger, Lenis y Tailwind v4, *mobile-first* y preparada para publicarse como app Android/iOS con Capacitor.
- ⚙️ **Comunidad IT/OT**: dirijo [tecnoplc.com](https://www.tecnoplc.com), donde comparto programación de sistemas Siemens y nuevas tecnologías para la industria.

## 🌐 Proyectos públicos

| Proyecto | Qué es | Stack | |
|:--|:--|:--|:-:|
| 💼 **Portfolio** | Mi paso de la automatización industrial al desarrollo Full-Stack | HTML5 · CSS3 · JS | [![Ver](https://img.shields.io/badge/Web-0078D4?style=flat-square&logo=googlechrome&logoColor=white)](https://angelsandev.github.io/portfolio) |
| 🕷️ **Comparador web** | Scraping masivo para auditorías técnicas: **−95 % de tiempo** | Python · Selenium · Playwright · asyncio | [![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/angelsandev/comparador_web) |
| 🚀 **Astro PDF Gate** | Gestión de descargas técnicas con **100 % en Core Web Vitals** | Astro · TypeScript · NestJS · MySQL/TypeORM | <!-- TODO: comprobar el nombre real del repo --> [![Repo](https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github)](https://github.com/angelsandev/astro-pdf-gate) |
| ⚽ **App Entrenadores** | Equipos, entrenamientos y tácticas (proyecto final de DAW) | Vue.js · Laravel · MySQL · JWT | 🚧 |
| ☁️ **El Tiempo** | Meteorología con geolocalización y APIs externas | JS ES6 · Fetch API | [![Demo](https://img.shields.io/badge/Demo-2ea44f?style=flat-square&logo=googlechrome&logoColor=white)](https://angelsandev.github.io/ELTIEMPO/) |
| 🛸 **Star Wars Explorer** | Explorador de la saga con filtrado y asincronía | JS ES6 · Fetch API | [![Demo](https://img.shields.io/badge/Demo-2ea44f?style=flat-square&logo=googlechrome&logoColor=white)](https://angelsandev.github.io/StarWars_API/) |
| ⚙️ **TecnoPLC.com** | Portal de formación en automatización y PLC | WordPress · SEO | [![Web](https://img.shields.io/badge/Web-F28C28?style=flat-square&logo=wordpress&logoColor=white)](https://www.tecnoplc.com) |

## 🛠️ Stack

| Área | Tecnologías |
|:--|:--|
| **Frontend** | <img src="https://skillicons.dev/icons?i=ts,js,react,vue,astro,vite,tailwind,html,css" height="36" alt="Frontend" /> ![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=gsap&logoColor=black) ![Motion](https://img.shields.io/badge/Motion-0055FF?style=flat-square&logo=framer&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white) |
| **Backend** | <img src="https://skillicons.dev/icons?i=py,fastapi,nodejs,nestjs,php,laravel" height="36" alt="Backend" /> ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Datos** | <img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite,mongodb,redis" height="36" alt="Datos" /> ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **IA aplicada** | ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Qwen](https://img.shields.io/badge/Qwen_3-615CED?style=flat-square&logo=qwen&logoColor=white) ![RAG](https://img.shields.io/badge/RAG_·_Docling-5A3E9B?style=flat-square) ![Agents](https://img.shields.io/badge/Agentes_·_Tool_calling_·_Evals-1F6FEB?style=flat-square) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white) |
| **IoT / LoRaWAN** | ![LoRaWAN](https://img.shields.io/badge/LoRaWAN-1B998B?style=flat-square) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![Mosquitto](https://img.shields.io/badge/Mosquitto-3C5280?style=flat-square&logo=eclipsemosquitto&logoColor=white) ![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white) ![WebSockets](https://img.shields.io/badge/WebSockets-333333?style=flat-square) ![Milesight](https://img.shields.io/badge/Milesight_·_Robustel_·_Advantech-0098D8?style=flat-square) |
| **Automatización** | ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![Google](https://img.shields.io/badge/Gmail_·_Calendar_APIs-4285F4?style=flat-square&logo=google&logoColor=white) ![Holded](https://img.shields.io/badge/Holded_API-FF5A5F?style=flat-square) <img src="https://skillicons.dev/icons?i=selenium" height="22" alt="Selenium" /> ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square) |
| **DevOps & Cloud** | <img src="https://skillicons.dev/icons?i=docker,nginx,linux,ubuntu,bash,aws,git,github" height="36" alt="DevOps" /> ![Portainer](https://img.shields.io/badge/Portainer-13BEF9?style=flat-square&logo=portainer&logoColor=white) ![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?style=flat-square&logo=digitalocean&logoColor=white) ![Hetzner](https://img.shields.io/badge/Hetzner-D50C2D?style=flat-square&logo=hetzner&logoColor=white) |
| **Industrial (OT)** | ![TIA Portal](https://img.shields.io/badge/TIA_Portal-009999?style=flat-square&logo=siemens&logoColor=white) ![Step 7](https://img.shields.io/badge/Step_7-009999?style=flat-square&logo=siemens&logoColor=white) ![MicroWin](https://img.shields.io/badge/MicroWin-009999?style=flat-square&logo=siemens&logoColor=white) ![WinCC](https://img.shields.io/badge/WinCC_Unified-005850?style=flat-square&logo=siemens&logoColor=white) ![SCL](https://img.shields.io/badge/SCL_/_ST-007ACC?style=flat-square) ![SCADA](https://img.shields.io/badge/SCADA_/_HMI-FF6600?style=flat-square) ![PROFINET](https://img.shields.io/badge/TCP/IP_·_PROFINET-E34F26?style=flat-square) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![VBScript](https://img.shields.io/badge/VBScript-21759B?style=flat-square) |
| **Herramientas** | <img src="https://skillicons.dev/icons?i=vscode,postman,figma,wordpress" height="36" alt="Herramientas" /> ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) ![Scrum](https://img.shields.io/badge/Scrum_/_Kanban-000000?style=flat-square) |

## 🧩 Cómo trabajo

- 📐 **Arquitectura clara**: *vertical slicing* por dominio, TypeScript estricto y dependencias con versión fija.
- 🔁 **Releases con trazabilidad**: versionado semántico, CHANGELOG en cada versión, tags y scripts de deploy con comprobaciones previas.
- ✅ **Verificación real**: pruebas en navegador con Playwright a 1440 y 390 px antes de cerrar cada cambio, y evals para la IA.
- 🔐 **Seguridad por diseño**: secretos fuera de Git, solo lectura donde importa e IA sin salida a internet.

---

<div align="center">

Hecho con ❤️ por [**Ángel Sánchez Guillén**](https://github.com/angelsandev)

</div>
