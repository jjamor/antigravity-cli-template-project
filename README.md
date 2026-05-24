# Antigravity CLI Learning Repository 🚀

¡Bienvenido al repositorio de aprendizaje de **Antigravity CLI**! Este espacio está diseñado como un entorno limpio, optimizado y estructurado para experimentar, desarrollar y aprender a colaborar con agentes de inteligencia artificial avanzados a través de la terminal y entornos interactivos.

---

## 🌱 Origen y Configuración Inicial (Desde Cero)

Para aquellos que quieran entender cómo se originó este repositorio o cómo recrearlo desde cero, estos fueron los pasos exactos que seguimos:

1. **Inicialización del Repositorio Git local**:
   Se creó una carpeta vacía para el proyecto y se inicializó como un repositorio Git:
   ```bash
   git init antigravity-cli-learning
   cd antigravity-cli-learning
   ```
2. **Generación de la Estructura Antigravity**:
   Se solicitó al agente de IA (Antigravity) crear la estructura de archivos y directorios de soporte para comenzar a programar de manera asistida:
   - Los archivos de nivel raíz: `README.md` y `ANTIGRAVITY.md`.
   - La carpeta de contexto y memoria persistente: `.antigravity/` (conteniendo `contexto.md`, `memoria.md` y `tareas.md`).

Esto se hizo pidiendo a Antigravity CLI algo similar a:

> _Quiero hacer en este repositorio una estructura de ficheros para trabajar con antigravity CLI, es decir, ficheros README.md, ANTIGRAVITY.md, y ficheros de uso interno en antigravity para guardar contexto, memorias, etc._

Con estos dos sencillos pasos, el repositorio quedó listo y optimizado para la colaboración asistida por IA.

---

## 📂 Estructura del Repositorio

Para facilitar la interacción con los agentes de IA y mantener un control total sobre el estado del proyecto, hemos establecido la siguiente estructura de archivos especializada:

* **[README.md](README.md)**: Este archivo. Guía de inicio rápido y presentación del proyecto.
* **[ANTIGRAVITY.md](ANTIGRAVITY.md)**: Reglas de comportamiento, directrices de diseño y políticas de automatización que todos los agentes de IA deben leer y respetar en este repositorio.
* **[LICENSE](LICENSE)**: Licencia de software MIT permisiva y de código abierto.
* **📂 [.antigravity/](.antigravity)**: Cerebro local y persistente para la IA.
  * **[contexto.md](.antigravity/contexto.md)**: Arquitectura, stack tecnológico, dependencias y flujos de ejecución.
  * **[memoria.md](.antigravity/memoria.md)**: Registro histórico de decisiones técnicas, lecciones aprendidas y estado evolutivo.
  * **[tareas.md](.antigravity/tareas.md)**: Lista de tareas (TODO) global y persistente.

---

## 🛠️ Guía de Inicio Rápido

### 1. Instalación de Antigravity CLI (`agy`)

Para poder interactuar con este repositorio y trabajar en un proyecto de forma asistida por IA, necesitas instalar la interfaz de línea de comandos de Antigravity (`agy`):

* **En Windows (PowerShell):**
  Ejecuta el siguiente comando en una ventana de PowerShell:
  ```powershell
  irm https://antigravity.google/cli/install.ps1 | iex
  ```
* **Otros sistemas operativos (macOS / Linux):**
  Por favor, consulta la guía de instalación correspondiente en la [Web Oficial de Antigravity CLI](https://antigravity.google/cli).

Una vez realizada la instalación, reinicia tu terminal y comprueba que se ejecuta correctamente con:
```bash
agy --version
```

### 2. Comandos Slash Destacados
Cuando estés interactuando con el agente de Antigravity, puedes utilizar o sugerir los siguientes comandos especiales en la interfaz de chat:
* `/goal`: Utilízalo cuando quieras delegar una tarea compleja o de larga duración. El agente trabajará de forma exhaustiva y no se detendrá hasta lograr el objetivo planteado.
* `/schedule`: Ideal para configurar tareas periódicas (cron) o recordatorios puntuales (p. ej., "avísame en 5 minutos para revisar la compilación").
* `/grill-me`: Ejecuta una entrevista interactiva donde el agente te hará preguntas clave para alinear decisiones de diseño e implementación complejas antes de tocar el código.

---

## 🤝 Buenas Prácticas de Colaboración con IA

1. **Mantén la Memoria Actualizada**: Cada vez que realices cambios estructurales o tomes decisiones de arquitectura importantes, asegúrate de que el agente registre el cambio en `.antigravity/memoria.md`.
2. **Usa el Sistema de Tareas**: Gestiona el avance del proyecto a través de `.antigravity/tareas.md`. Esto permite que diferentes sesiones de agentes continúen el trabajo de forma transparente.
3. **Estándares rigurosos**: Exige siempre al agente que valide el código, use tipografías/paletas modernas en desarrollos web, y mantenga limpio el repositorio.

---

Desarrollado con ❤️ para potenciar la programación conjunta con Inteligencia Artificial.
