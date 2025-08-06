## 1. Alcance:

- Modos de juego incluidos: Ritmo auditivo, Reflejos auditivos y Memoria auditiva
- Funcionalidades básicas:
    - Interfaz 100 % sonora con guía por voz/text-to-speech.
    - Navegación y selección de opciones por teclado.
    - Registro de usuario y puntuaciones.
    - Retroalimentación auditiva (acierto/fallo) y resumen de puntaje.
- Excluye:
    - Multijugador, panel de administración, estadísticas avanzadas o niveles adicionales más allá del primer prototipo.

## 2. Dimensiones del sistema y Requisitos no funcionales

### Dimensiones estimadas

- Usuarios simultáneos iniciales: hasta 50 (entorno educativo/grupal).
- Pico de peticiones: 20 peticiones/segundo (navegación menú + juego).
- Latencia objetivo: < 300 ms para respuesta de audio.

### Requisitos no funcionales

- **Accesibilidad**: El sistema debe ser completamente utilizable por personas con discapacidad visual (ceguera o baja visión), sin depender de elementos gráficos
    
    🔹 **Implementación en tu stack:**
    
    - **HTML5 semántico:** usar etiquetas como `<nav>`, `<button>`, `<main>`, etc.
    - **Roles ARIA:** por ejemplo, `aria-label`, `aria-live`, `aria-pressed`.
    - **Audio guía:** usar **Web Audio API** o `<audio>` con `autoplay` para guías habladas.
    - Compatible con lectores de pantalla (NVDA, JAWS, VoiceOver).
    
    🔹 **Dificultad:**
    
    **Media**, pero totalmente viable.
    
    Requiere probar con usuarios reales y leer la [[especificación WCAG 2.1](https://www.w3.org/WAI/standards-guidelines/wcag/)](https://www.w3.org/WAI/standards-guidelines/wcag/) (mínimo nivel AA).
    
- **Usabilidad**:  La aplicación debe ser fácil de entender, con controles simples (solo teclado) y retroalimentación clara.

🔹 **Implementación en tu stack:**

- Guía por voz automática en cada vista.
- Feedback sonoro inmediato (acierto/fallo).
- Flujos lógicos, sin sobrecargar al usuario con opciones.

🔹 **Dificultad:**

**Media**.

No necesitas librerías avanzadas. Solo buena UX auditiva y simplificar la navegación.

- **Rendimiento**: El tiempo de respuesta entre el input del jugador y la respuesta sonora debe ser menor a **300 milisegundos**.

🔹 **Implementación en tu stack:**

- Precargar los sonidos o textos convertidos a audio localmente.
- Minimizar llamadas al backend.
- Usar Python Flask o FastAPI con respuestas rápidas y asincronía si es necesario.
- Usar Web Audio API para reproducción inmediata.

🔹 **Dificultad:**

**Media**, pero manejable si evitas depender de servicios externos para cada interacción en tiempo real.

- **Escalabilidad**: El sistema debe poder crecer ligeramente si se aumenta el número de usuarios o se añade más contenido (más modos de juego, estadísticas).

🔹 **Implementación en tu stack:**

- Código modular en Python y JS.
- Separar el backend de la lógica de audio y datos.
- Desplegar con Docker en Heroku, Render o AWS con capacidad para escalar horizontalmente.

🔹 **Dificultad:**

**Baja a media**.

Para el MVP no necesitas un sistema complejo de microservicios. Solo organizar bien el código desde el inicio

- **Disponibilidad**: El juego debe estar disponible la mayoría del tiempo (mínimo 99%) para los usuarios.

🔹 **Implementación en tu stack:**

- Usar **Heroku** o **Render** con plan gratuito o básico.
- Monitorear errores con logs simples.
- Usar entornos como Docker para evitar "funciona en mi máquina".

🔹 **Dificultad:**

**Baja**.

Con los servicios en la nube mencionados, es fácil tener tu app corriendo sin caídas críticas.

- **Seguridad**: Los datos del usuario deben protegerse adecuadamente (contraseña, correo, puntuaciones).

🔹 **Implementación en tu stack:**

- Autenticación con JWT (Python `pyjwt`)
- Hash de contraseñas con `bcrypt`
- Validación de inputs para evitar ataques XSS/SQLi
- Usar HTTPS obligatorio (Heroku/Render lo proveen)

🔹 **Dificultad:**

**Media**.

Fácil si sigues buenas prácticas básicas de seguridad web.

- **Mantenibilidad:**  El sistema debe permitir cambios, mejoras y arreglos de manera sencilla.

🔹 **Implementación en tu stack:**

- Separar frontend (JS/HTML) y backend (Python).
- Documentar funciones y rutas.
- Usar un archivo `.env` para configuraciones.
- Control de versiones en Git + estructura modular.

🔹 **Dificultad:**

**Baja**.

Depende más del orden que del stack.

- Compatibilidad: La app debe funcionar correctamente en navegadores modernos (Chrome, Firefox, Edge, Safari) y en distintos sistemas operativos.

🔹 **Implementación en tu stack:**

- Evitar tecnologías dependientes de un sistema (por ejemplo, evitar Flash o plugins).
- Probar en al menos 2 navegadores y con lector de pantalla activo.
- Usar APIs estándar como `Web Audio API` y `localStorage`.

🔹 **Dificultad:**

**Media**.

Necesita pruebas en distintas combinaciones, pero no implica cambios grandes.

## 3. Modelado de dominio

### Entidades principales

- **Usuario**: Persona que utiliza la aplicación, puede tener una o más partidas.
- **Partida**: Representa una sesión de juego, incluyendo modo, duración y resultados.
- **Nivel**: Define la configuración de un modo de juego específico (ej: ritmo, memoria).
- **Puntuacion**: Resultado cuantitativo obtenido al finalizar una partida.
- **Audio**: Archivos de sonido utilizados durante el juego (instrucciones, feedback).

## Diagrama ER


<img width="1726" height="1091" alt="DIAG-ER" src="https://github.com/user-attachments/assets/ed3b63ad-844a-40ca-9312-6ea09ffe8b41" />



## **4. Descripción de los Componentes**

Cada componente representa una parte modular del sistema. A continuación se enumeran y describen los **componentes clave** del MVP, junto con las tecnologías específicas que usarás para construirlos:

### 1. **Cliente Web (Frontend)**

- **Función:** Interfaz accesible por teclado y auditiva (no visual).
- **Responsabilidades:**
    - Reproducir audio con guía por voz.
    - Detectar eventos de teclado.
    - Navegar por los modos de juego y ejecutarlos.
- **Tecnologías:**
    - HTML5 semántico + etiquetas ARIA.
    - CSS3 para diseño responsive básico.
    - JavaScript puro + Web Audio API para manejar reproducción de sonidos.

---

### 2. **Servidor Web (Backend)**

- **Función:** Gestionar rutas de la API, lógica del juego, usuarios, partidas y puntuaciones.
- **Responsabilidades:**
    - Manejar autenticación (registro/login).
    - Controlar lógica de juego por nivel.
    - Servir datos al frontend.
- **Tecnologías:**
    - Python con **Flask** o **FastAPI**.
    - Autenticación con JWT.
    - Seguridad con `bcrypt`.

---

### 3. **Base de Datos**

- **Función:** Almacenar y gestionar información persistente.
- **Responsabilidades:**
    - Almacenar usuarios, partidas, niveles y puntuaciones.
- **Tecnologías:**
    - **PostgreSQL** (o SQLite para pruebas locales).
    - ORM: SQLAlchemy o Tortoise (opcional).

---

### 4. **Gestor de Archivos de Audio**

- **Función:** Gestionar audios precargados o generados (TTS).
- **Responsabilidades:**
    - Entregar audios al frontend.
    - Almacenar rutas de archivo.
- **Tecnologías:**
    - Servidor de archivos estáticos (Flask) o Google Cloud TTS (si generas voces dinámicamente).

---

### 5. **Autenticación y Seguridad**

- **Función:** Asegurar la identidad de los usuarios.
- **Responsabilidades:**
    - Registrar y autenticar usuarios.
    - Proteger rutas sensibles.
- **Tecnologías:**
    - JWT (`pyjwt`) y `bcrypt`.

---

### 6. **Infraestructura y despliegue**

- **Función:** Hospedar el sistema y permitir acceso externo.
- **Tecnologías:**
    - **Docker** para contenerizar la app.
    - **Heroku**, **Render** o **AWS** para desplegar.

<h2><strong>6. Tecnologías a Emplear</strong></h2>

Componente | Herramienta / Tecnología | Justificación
-- | -- | --
Frontend | HTML5, CSS3, JavaScript, Web Audio API | Compatible con navegadores, accesible
Accesibilidad | ARIA, atributos semánticos, aria-live | Requerido para lectores de pantalla
Backend (API) | Python + Flask o FastAPI | Ligero, fácil de usar, buen rendimiento
Autenticación | JWT (pyjwt), bcrypt | Seguridad sin complejidad
Base de Datos | PostgreSQL o SQLite (dev) | Relacional, escalable, robusto
Audio | Archivos MP3 / OGG, Google TTS (opcional) | Fácil de servir desde Flask / CDN
Despliegue | Docker, Heroku / Render / AWS | Infraestructura simple y gratuita (opcional)
Gestión del código | Git + GitHub | Versionamiento colaborativo


<!-- notionvc: ef608c24-17cb-4acb-9595-916182277b05 -->