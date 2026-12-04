# TutorByte (`qwen-tutor-programacion`): Sistema de Tutoría Inteligente en Programación

Plataforma web híbrida de asistencia automatizada para el aprendizaje de programación y algoritmos, potenciada por **Qwen 2.5-7B-Instruct** (cuantizado a 4 bits) y gobernada por una **Máquina de Estados Finitos (FSM)** determinista que garantiza retroalimentación socrática sin entrega directa de soluciones completas (*non-spoiler*).

---

## Acerca del Proyecto

**TutorByte** desacopla la interfaz de desarrollo web y la ejecución aislada de código respecto a la capa de inferencia neuronal mediante una arquitectura distribuida de tres niveles:

1. **Capa de Presentación (`src/frontend/`):** Aplicación web reactiva construida con **React 19, Vite y Tailwind CSS** que integra un editor de código (**Monaco Editor**), terminal interactiva, recorrido guiado de bienvenida y un motor nativo de visualización algorítmica paso a paso.
2. **Capa de Orquestación y Ejecución Local (`src/backend/`):** Servidor ligero en **Node.js, Express 5 y Socket.IO** conectado a una base de datos local **SQLite** (`better-sqlite3`) para autenticación de usuarios, persistencia de sesiones y compilación/ejecución multi-lenguaje en tiempo real.
3. **Capa de Inferencia y Control (`src/Qwen_Tutor.ipynb`):** Servicio en Python ejecutado en entorno con GPU (local o Google Colab mediante túnel inverso `ngrok`) que aloja el modelo **Qwen 2.5-7B-Instruct** en formato NF4 de 4 bits, el enrutador FSM de siete estados, el cálculo de frustración por ventana deslizante y los filtros de seguridad post-generación.

---

## Características Principales

- **Control Determinista por Máquina de Estados Finitos (FSM):** Conmuta dinámicamente las políticas de generación entre 7 estados operativos (`TUTOR_BASE`, `RESTRINGIDO`, `DEBUGGING`, `COMPETITIVO`, `EMPATIA`, `VISUALIZACION` y `REVISION`) a partir del análisis de intención y de un índice de frustración acumulado ($F_t$).
- **Blindaje contra Fugas de Código (*Non-Spoiler Guardrails*):** Combina gestión de ventana deslizante *FIFO* (techo de 8,192 tokens), refuerzo de cola (*Tail Reinforcement*) e interceptores de expresiones regulares posteriores a la inferencia para bloquear entregas de código completo.
- **Compilador y Terminal Interactiva Multi-lenguaje:** Ejecución aislada (*sandbox*) mediante WebSockets con soporte para entrada estándar (`stdin`) en **Python, JavaScript, C, C++, Java y PHP**.
- **Visualización Interactiva de Algoritmos:** Renderizado gráfico paso a paso directamente en la interfaz para algoritmos de ordenamiento y estructuras de datos.
- **Gestión de Usuarios y Sesiones:** Registro e inicio de sesión con contraseñas cifradas (`bcrypt`), historial persistente en SQLite, reordenamiento y renombrado de conversaciones.
- **Tour Guiado Interactivo:** Recorrido de incorporación con chats de demostración precargados para explorar el método socrático, el compilador y el modo competitivo.

---

## Stack Tecnológico

| Capa | Tecnologías y Librerías |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, Tailwind CSS 4, Monaco Editor, D3.js, Lucide React, React Markdown, Socket.IO Client |
| **Backend** | Node.js, Express 5, Socket.IO 4, Axios, bcrypt, CORS, dotenv |
| **Base de Datos** | SQLite (`better-sqlite3`) |
| **Inferencia IA / NLP** | Python, Qwen 2.5-7B-Instruct (cuantización NF4 de 4 bits con `bitsandbytes`), FastAPI / `ngrok` |

---

## Requisitos Previos

- **Node.js:** Se recomienda **v22 LTS** para compatibilidad directa con binarios precompilados de `better-sqlite3`.
- **Python 3.10+:** Requerido para ejecutar scripts de Python en el compilador integrado y/o desplegar el servidor de inferencia.
- **Compiladores e intérpretes opcionales en el `PATH` del sistema** (según los lenguajes que se deseen ejecutar en el panel de código):
  - `python3` / `python` (Python)
  - `node` (JavaScript)
  - `gcc` (C)
  - `g++` (C++17)
  - `javac` y `java` (Java)
  - `php` (PHP)
- **Entorno con GPU:** GPU local con al menos 6 GB de VRAM o una instancia gratuita de **Google Colab** (GPU NVIDIA Tesla T4 de 16 GB) para ejecutar `src/Qwen_Tutor.ipynb`.

---

## Instalación y Configuración

Debido a la estructura modular del proyecto, las dependencias de Node.js se gestionan en tres niveles dentro del directorio `src/` (`src/`, `src/frontend/` y `src/backend/`).

### 1. Clonar el Repositorio e Ingresar a `src`

```bash
git clone https://github.com/Venuz25/qwen-tutor-programacion.git
cd qwen-tutor-programacion/src
```

### 2. Instalar Dependencias de Node.js

Ejecuta la instalación tanto en `src/` (orquestador con `concurrently`) como en los subproyectos `frontend` y `backend`:

```bash
# 1. Dependencias del orquestador en src/
npm install

# 2. Dependencias del cliente web (React + Vite)
npm install --prefix frontend

# 3. Dependencias del servidor local (Express + Socket.IO + SQLite)
npm install --prefix backend
```

> **Nota sobre `better-sqlite3` en Windows o Node.js v24+:** Si al iniciar el backend aparece un error indicando que no se encuentra el binario nativo `better_sqlite3.node`, actualiza o recompila el módulo dentro de `src/` ejecutando:
> ```bash
> npm install better-sqlite3@latest --prefix backend
> ```
> *(Si tu sistema no cuenta con las herramientas de compilación de C++ de Windows, cambia a **Node.js v22 LTS**).*

### 3. Desplegar el Motor de Inferencia (Qwen 2.5)

1. Abre el archivo `src/Qwen_Tutor.ipynb` en **Google Colab** (con aceleración por hardware GPU activada) o en tu entorno local de Jupyter.
2. Ejecuta todas las celdas del notebook para descargar **Qwen 2.5-7B-Instruct** en 4 bits y abrir el túnel público con `ngrok`.
3. Copia la URL pública generada (por ejemplo: `https://xxxx-xx-xx-xx.ngrok-free.app/generate`).

### 4. Configurar Variables de Entorno

Crea un archivo `.env` dentro de `src/backend/` (`src/backend/.env`) con la URL de tu endpoint de inferencia y el puerto del servidor local:

```env
IA_URL=https://tu-url-de-ngrok.ngrok-free.app/generate
PORT=5000
```

*(Si ejecutas el servidor de inferencia localmente en la misma máquina, utiliza `IA_URL=http://127.0.0.1:8000/generate`).*

### 5. Ejecutar la Aplicación

Desde la carpeta `qwen-tutor-programacion/src`, inicia simultáneamente el cliente frontend y el servidor backend:

```bash
npm run dev
```

Una vez iniciados ambos servicios:
- **Frontend (Interfaz Web):** `http://localhost:5173`
- **Backend (API REST y WebSockets):** `http://localhost:5000`

---

## Referencia Rápida de Endpoints y WebSockets

### API REST (`src/backend/index.js`)

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/register` | Registra un nuevo usuario en SQLite con contraseña cifrada (`bcrypt`). |
| `POST` | `/api/login` | Autentica credenciales de usuario. |
| `GET` | `/api/chats` | Lista todas las conversaciones del usuario autenticado (`x-user`). |
| `POST` | `/api/chats` | Crea una nueva sesión de chat. |
| `GET` | `/api/chats/:id` | Recupera el historial de mensajes de un chat específico. |
| `PUT` | `/api/chats/:id` | Actualiza el título de una conversación. |
| `DELETE` | `/api/chats/:id` | Elimina permanentemente un chat. |
| `POST` | `/api/chats/:id/messages` | Guarda el mensaje del usuario, consulta el endpoint `IA_URL` con el estado FSM y persiste la respuesta del tutor. |

### Eventos Socket.IO (`src/backend/executor.js`)

- `start_execution`: Compila y ejecuta código en el servidor aislado (`{ code, language }`).
- `terminal_input`: Envía entrada estándar (`stdin`) al proceso en ejecución.
- `stop_execution`: Finaliza de manera segura el subproceso activo y limpia los archivos temporales.

---

## Guía de Uso

1. **Registro e Inicio de Sesión:** Ingresa a `http://localhost:5173` y crea una cuenta local para almacenar tus sesiones en `src/backend/tutor.db`.
2. **Tour Guiado:** Sigue el recorrido interactivo inicial para conocer el funcionamiento de los chats de estudio, el compilador y el modo competitivo.
3. **Consulta Socrática:** Escribe tus dudas algorítmicas o pega fragmentos de código en el chat. El sistema enrutará tu mensaje según el estado detectado y responderá con pistas graduales o esqueletos con marcadores `# TODO`.
4. **Compilador Integrado:** Abre el panel lateral de código, selecciona el lenguaje (`Python`, `JavaScript`, `C`, `C++`, `Java` o `PHP`) y haz clic en **Ejecutar** para probar tu solución e interactuar con la consola.
5. **Visualización Algorítmica:** Solicita visualizar algoritmos de ordenamiento o estructuras de datos para desplegar la animación paso a paso directamente dentro de la conversación.

---

## Estructura del Proyecto

```text
qwen-tutor-programacion/
├── src/
│   ├── backend/                    # Servidor local (Node.js, Express, Socket.IO, SQLite)
│   │   ├── models/
│   │   │   ├── db.js               # Esquema y consultas SQLite (usuarios, chats, mensajes)
│   │   │   └── test_message.js     # Utilidad de pruebas de mensajes
│   │   ├── executor.js             # Ejecución aislada y compilación multi-lenguaje
│   │   ├── index.js                # API REST, autenticación y servidor WebSockets
│   │   ├── nodemon.json            # Configuración de recarga automática en desarrollo
│   │   └── package.json            # Dependencias del backend
│   │
│   ├── frontend/                   # Cliente web (React, Vite, Tailwind CSS)
│   │   ├── src/
│   │   │   ├── assets/             # Recursos gráficos
│   │   │   ├── components/         # ChatSection, CodeCompiler, GuidedTour, Sidebar
│   │   │   ├── viz/                # Motor de visualización algorítmica (D3 / React)
│   │   │   │   ├── algorithms/     # Generadores de pasos (sorting.js, structures.js)
│   │   │   │   ├── renderers/      # Renderizadores visuales (SortingRenderer, StructureRenderer)
│   │   │   │   ├── VizCard.jsx
│   │   │   │   ├── VizEngine.jsx
│   │   │   │   └── VizWindow.jsx
│   │   │   ├── App.css
│   │   │   ├── App.jsx
│   │   │   ├── index.css
│   │   │   └── main.jsx
│   │   ├── eslint.config.js
│   │   ├── index.html
│   │   ├── postcss.config.js
│   │   ├── tailwind.config.js
│   │   ├── vite.config.js
│   │   └── package.json            # Dependencias del frontend
│   │
│   ├── Qwen_Tutor.ipynb            # Notebook de inferencia (Qwen 2.5-7B 4-bit + FSM + ngrok)
│   └── package.json                # Scripts raíz en src/ (concurrently)
│
├── .gitignore
├── README.md
└── Documentacion
   ├── Articulo_v1.pdf                 # Primera versión del articulo
   ├── Articulo_v1-latex.tex           # Código latex de la primera versión del articulo
   └── TutorQwen.pdf                   # Documentación técnica del proyecto
```

---

<div align="center">
  <strong>© 2026 | <a href="https://github.com/Venuz25">Areli Guevara</a></strong>
</div>

```
