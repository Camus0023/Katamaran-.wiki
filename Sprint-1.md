## Sección 1. Resumen Ejecutivo

### Descripción del Negocio
Katamaran es una aplicación de **videojuegos auditivos** diseñada para personas con discapacidad visual. Busca resolver la falta de accesibilidad en la industria del gaming, ofreciendo tres modos de juego (Ritmo, Reflejos y Memoria Auditiva) con controles simples.  
La propuesta de valor es clara: **inclusión, entretenimiento y estimulación cognitiva**.

### Fundadores / Equipo de Gestión
Equipo multidisciplinario con experiencia en desarrollo de software, diseño sonoro, accesibilidad y marketing digital. Complementariedad clara en sus habilidades para abordar tanto lo técnico como lo social.

### Productos / Servicios
- Juegos 100% auditivos, innovadores frente a la oferta tradicional.  
- Diferenciación: interfaz simplificada y accesible.  
- Alineados con las necesidades del mercado desatendido de personas ciegas o con baja visión.

### Mercado Objetivo
- Personas con discapacidad visual (253M global, 36M ciegas, 217M baja visión).  
- Instituciones educativas, centros de rehabilitación y ONGs.  
- Fortalezas: nicho claro y con baja competencia.  
- Debilidades: recursos iniciales limitados.

### Competencia
- Directos: startups locales con juegos auditivos simples.  
- Indirectos: fundaciones, apps de entrenamiento auditivo, empresas internacionales de accesibilidad.  
Katamaran se diferencia por ser el **“primer escalón” accesible al gaming**.

### Objetivos a Corto y Largo Plazo
- **Corto plazo:** terminar desarrollo, lanzar MVP, alcanzar primeras 100k descargas.  
- **Largo plazo:** expandir catálogo de juegos, internacionalización, alianzas estratégicas y uso de nuevas tecnologías.

---

## Sección 2. Descripción del Negocio

### Historia y Antecedentes
Nace en Medellín como respuesta a la exclusión de personas con discapacidad visual en los videojuegos. Hito inicial: desarrollo de un prototipo probado con usuarios reales.

### Misión y Visión
- **Misión:** democratizar el entretenimiento digital mediante experiencias de juego auditivas inclusivas.  
- **Visión:** convertirse en la plataforma líder mundial de juegos accesibles basados en audio.

### Presentación (MVP V1)
Prototipo funcional probado con usuarios, con resultados positivos en jugabilidad e inclusión.

### Valores
- Inclusión  
- Innovación  
- Accesibilidad  
- Impacto social  
Estos valores se reflejan en la cultura empresarial y en el producto.

---

## Sección 3. Análisis del Mercado

### Investigación de Mercado
- Basada en datos OMS y estudios de accesibilidad (AbleGamers).  
- Mercado global en crecimiento, aún desatendido.  
- Fuentes confiables y actualizadas.

### Segmentación del Mercado
- Adultos con discapacidad visual.  
- Familias que buscan herramientas inclusivas.  
- Instituciones educativas/ONGs.

### Clientes Objetivo
- Personas ciegas/baja visión interesadas en entretenimiento cognitivo.  
- Familias que buscan inclusión.  
- Organizaciones con programas educativos y terapéuticos.

### Análisis de Competencia
- Brechas: falta de productos de iniciación accesibles.  
- Katamaran capitaliza un **nicho especializado** no cubierto por apps auditivas genéricas ni fundaciones.

---

## Sección 4. Producto o Servicio

### Descripción del Producto / Servicio
- **Ritmo Auditivo:** coordinación y música.  
- **Reflejos Auditivos:** reacción rápida a sonidos.  
- **Memoria Auditiva:** recordar secuencias de audio.  
Beneficios: entretenimiento inclusivo y mejora cognitiva.

### Propuesta de Valor
**Plataforma 100% auditiva y accesible**, única en el mercado, que elimina barreras visuales.

### Ciclo de Vida del Producto
- Actualmente en **introducción (MVP)**.  
- Estrategias: ampliar catálogo, actualizaciones regulares y retención de usuarios.

---

## Sección 5. Implementación

### Cronograma
- **Pre-lanzamiento:** pruebas beta, identidad visual, marketing inicial.  
- **Primer año:** lanzamiento oficial, 100k descargas y 10k usuarios de pago.  
- **5 años:** expansión internacional, alianzas estratégicas, nuevas tecnologías.

### Hitos Clave
- Lanzamiento MVP.  
- Primeras 100k descargas.  
- Alianzas con ONGs y educativas.  
- Internacionalización.  
- Integración de IA y nuevas experiencias auditivas.

### Recursos Necesarios
- **Humanos:** desarrolladores, diseñadores de sonido, especialistas en accesibilidad, marketing.  
- **Financieros:** inversión inicial de $100k USD.  
- **Tecnológicos:** Unity, librerías de audio espacial, servidores escalables.  
- **Redes:** alianzas con ONGs, instituciones y plataformas digitales.

## Sección 6. Casos de Pruebas (CP)

### Modo de Juego 1
- **CP-01:** Dada la situación en la que el jugador inicia el primer modo, cuándo se produce el evento de inicio, debe pasar que la asistente de voz explique claramente las reglas antes de que comience la partida.  
- **CP-02:** Dada la situación en la que el jugador interactúa con la flechita durante el minuto disponible, cuándo se produce la ejecución del temporizador, debe pasar que el juego dure exactamente un minuto y no finalice antes.  

**Evidencia de ejecución:**  
- Narración en momento erróneo → **BUG-01**.  
- Temporizador corta antes del minuto → **BUG-02**.  

---

### Modo de Juego 2
- **CP-03:** Dada la situación en la que el jugador accede al segundo modo, cuándo se produce la explicación inicial, debe pasar que se presente de forma clara para que el jugador entienda cómo jugar.  
- **CP-04:** Dada la situación en la que el jugador empieza el segundo modo, cuándo se produce el evento de inicio de la partida, debe pasar que el sistema ejecute el juego sin errores ni bloqueos.  

**Evidencia de ejecución:**  
- Explicación se presenta, pero el juego no funciona correctamente → **BUG-03** (bloqueo crítico).  

---

### Modo de Juego 3
- **CP-05:** Dada la situación en la que el jugador inicia el tercer modo, cuándo se produce la explicación previa, debe pasar que sea sencilla y comprensible.  
- **CP-06:** Dada la situación en la que el jugador juega el tercer modo, cuándo se producen las presentaciones de instrumentos, debe pasar que los instrumentos se muestren correctamente en pantalla.  

**Evidencia de ejecución:**  
- Explicación confusa y desajuste de instrumentos → **BUG-04**.  

---

### High Score (pendiente de usuarios)
- **CP-07:** Dada la situación en la que un jugador registrado termina una partida, cuándo se produce el guardado de resultados, debe pasar que el sistema guarde su puntuación.  
- **CP-08:** Dada la situación en la que un jugador registrado consulta su perfil, cuándo se produce la visualización del High Score, debe pasar que se muestre la puntuación más alta obtenida.  

**Evidencia de ejecución:**  
- High Score “quemado” y no guarda por usuario → **BUG-05**.  

---

## Reporte de Errores

- **BUG-01:** Narración en momento incorrecto (Modo 1).  
- **BUG-02:** Temporizador termina antes de lo esperado (Modo 1).  
- **BUG-03:** Juego no inicia correctamente (Modo 2).  
- **BUG-04:** Explicación confusa y desajuste en instrumentos (Modo 3).  
- **BUG-05:** High Score global quemado (sin usuarios).  

---

## Conexión HU–CP–Errores

- **HU7–HU12 (Modos de juego)** → conectan con **CP-01 a CP-06** → errores: **BUG-01, BUG-02, BUG-03, BUG-04**.  
- **HU16–HU18 (Perfil y progreso)** → conectan con **CP-07 y CP-08** → error: **BUG-05**.  

**Conclusión:** Existe trazabilidad clara entre Historias de Usuario (HU), Casos de Prueba (CP) y Reporte de Errores (BUG), lo cual garantiza control sobre la calidad del producto y facilita la gestión de correcciones en futuros sprints.

## Sección 7. Video del Software


https://github.com/user-attachments/assets/e4624e3f-afaf-40a5-b03b-172fc2baaa80

