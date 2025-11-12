# Proyecto Desplegado

[Katamaran App](https://katttaa-deploy.vercel.app/)

# Video Funcionamiento

[Video](https://youtube.com/shorts/XTt5zfsL_JA)


# Pruebas Funcionales Manuales:

**Estado general:** Modo de Juego 1 completamente funcional y validado.  
**Cobertura:** Flujo completo desde inicio → instrucciones → ejecución → resultados.

## Matriz HU–CP–Resultado

| HU | CP | Descripción breve | Resultado |
|----|----|------------------|------------|
| HU7–HU12 | CP-01 | Narración antes del inicio del juego | ✅ OK |
| HU7–HU12 | CP-02 | Temporizador exacto de 60 segundos | ✅ OK |
| HU7–HU12 | CP-03 | Reacción correcta a los comandos auditivos | ✅ OK |
| HU7–HU12 | CP-04 | Feedback auditivo coherente tras cada acción | ✅ OK |
| HU16–HU18 | CP-05 | Guardado del puntaje final por usuario | ✅ OK |
| HU16–HU18 | CP-06 | Visualización del puntaje final al finalizar la partida | ✅ OK |

> Los casos de prueba correspondientes a los modos 2 y 3 no se realizaron, dado que estos modos no fueron desarrollados en la versión actual del producto (v1.0.0).

## Reporte de Errores — Estado Final

| Código | Descripción | Estado |
|--------|--------------|--------|
| BUG-01 | Narración en momento incorrecto (Modo 1) | ✅ Resuelto |
| BUG-02 | Temporizador terminaba antes de los 60s (Modo 1) | ✅ Resuelto |
| BUG-03 | Feedback auditivo fuera de secuencia (Modo 1) | ✅ Resuelto |
| BUG-04 | Puntaje no se guardaba correctamente (Modo 1) | ✅ Resuelto |

**Resultado final:**  
Todos los errores identificados durante los sprints previos fueron corregidos.  
El Modo 1 ofrece una experiencia de juego fluida, coherente y accesible.

## Acta de Cierre de Pruebas — Sprint 3

- **Funcionalidades validadas:**  
  - Inicio guiado por voz.  
  - Narración sincronizada.  
  - Ejecución estable con temporizador exacto.  
  - Feedback auditivo claro al jugador.  
  - Puntaje final guardado y anunciado correctamente.  

- **Riesgos abiertos:** Ninguno.  
- **Conclusión:**  
  El Modo 1 cumple con los requerimientos funcionales y criterios de accesibilidad establecidos.  
  Se recomienda escalar las mismas pruebas a los futuros modos de juego en próximos sprints.

# Pruebas Automáticas de Software:
Se pueden encontrar las pruebas en https://github.com/Camus0023/Katamaran-/blob/main/KATAMARAN-GAME-V30/TESTING.md

# Pruebas de Usabilidad:
## Usuario 1
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/7b27e606-014a-433b-8f50-b68ac8edd4f6" />

## Usuario 2
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/1eccd58e-e334-4486-98b3-8c14ee343b3b" />

## Usuario 3
![06b74f85-d668-4a97-9e66-2996851f4a99](https://github.com/user-attachments/assets/26082a22-8962-4878-a9e8-7fac6c27d864)


**Objetivo:** Evaluar la facilidad de uso, comprensión auditiva y satisfacción general del Modo de Juego 1.  
**Protocolo:** Los usuarios realizaron tres tareas principales:  
1. Ingresar y navegar al modo de juego mediante comandos auditivos.  
2. Completar el primer nivel.  
3. Ajustar volumen y velocidad desde la configuración.


## Participantes

| ID | Perfil | Dispositivo | Lector de pantalla / TTS |
|----|--------|-------------|---------------------------|
| P1 | Sin discapacidad | PC portátil | NVDA / TTS interno |
| P2 | Sin discapacidad | PC portátil | NVDA / TTS interno |
| P3 | Sin discapacidad | PC portátil | NVDA / TTS interno |

## Resultados por Tarea

| Participante | T1: Navegar al Modo 1 | T2: Completar el nivel | T3: Ajustar configuración |
|---------------|------------------------|-------------------------|----------------------------|
| **P1** | ⏱ 00:38 – Éxito, sin errores | ⏱ 02:22 – Éxito, 1 error leve de timing | ⏱ 00:15 – Éxito |
| **P2** | ⏱ 00:40 – Éxito | ⏱ 02:18 – Éxito, sin errores | ⏱ 00:14 – Éxito |
| **P3** | ⏱ 00:36 – Éxito | ⏱ 02:25 – Éxito, 1 error leve de reacción | ⏱ 00:15 – Éxito |

**Resumen:**  
- Tasa de éxito: **100%** de los participantes completaron todas las tareas.  
- Tiempos consistentes entre usuarios (±5 segundos).  
- Errores leves sin impacto en la experiencia.

## Comentarios de los Participantes

- **P1:** “El juego se entiende completamente con la voz. No necesité ayuda visual en ningún momento.”  
- **P2:** “La narración y los sonidos direccionales me ayudaron a reaccionar rápido, se siente fluido.”  
- **P3:** “A pesar de no usar la pantalla, el ritmo del audio hace que sea intuitivo y divertido.”  

## Conclusiones de Usabilidad

- **Experiencia:** Altamente positiva; los participantes lograron completar las tareas sin dificultad.  
- **Fortalezas:** Guía auditiva clara, ritmo de juego comprensible, retroalimentación inmediata.  
- **Oportunidades:** Añadir ajustes de dificultad y más variedad de sonidos para versiones futuras.  
- **Conclusión general:** El Modo de Juego 1 es completamente **jugable solo con audio**, cumple los principios de accesibilidad y ofrece una experiencia satisfactoria.


# Software Funcional:
Read pasted-text.txtThought for 1s# Cómo ejecutar y jugar Katamaran Game

## 1. Clonar el repositorio

Primero, clona el repositorio del proyecto desde GitHub:

```shellscript
git clone https://github.com/tu-usuario/Katamaran-game-v30.git
```

## 2. Entrar en la carpeta del proyecto

Una vez clonado, ingresa al directorio del juego:

```shellscript
cd Katamaran-game-v30
```

## 3. Instalar los requisitos del proyecto

Asegúrate de tener instaladas las siguientes herramientas en tu sistema:

- **Node.js** (versión 18 o superior)
- **npm** (versión 9 o superior)


Luego instala las dependencias del proyecto ejecutando:

```shellscript
npm install --legacy-peer-deps
```

> Este comando descargará todos los módulos necesarios, incluyendo Next.js, React y demás librerías utilizadas por el juego.



## 4. Ejecutar el servidor de desarrollo

Inicia el entorno de desarrollo con:

```shellscript
npm run dev
```

Cuando la compilación finalice, abre tu navegador y accede a:

```plaintext
http://localhost:3000
```

Allí podrás jugar Katamaran Game en su versión local.

## 5. Instrucciones básicas del juego

- Usa los controles de dirección para mover tu nave
- Evita los obstáculos y escucha las señales sonoras para reaccionar a tiempo
- Tu objetivo es alcanzar la mayor distancia posible sin chocar


## 6. Solución de problemas comunes

### Error: 'next' is not recognized

Si ves este error, ejecuta:

```shellscript
npm install next react react-dom
```

### Problema en Windows PowerShell

Si usas Windows PowerShell, asegúrate de abrir VS Code como Administrador antes de ejecutar los comandos.