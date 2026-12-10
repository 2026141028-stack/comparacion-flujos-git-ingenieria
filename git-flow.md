# Git Flow

## 1. ¿Qué es Git Flow?

Git Flow es un modelo de trabajo basado en Git que permite organizar el desarrollo de software mediante diferentes ramas (branches).

Su objetivo es facilitar la colaboración entre programadores, mantener versiones estables y organizar las nuevas funcionalidades.

Fue propuesto por Vincent Driessen en 2010 y se utiliza principalmente en proyectos que manejan versiones planificadas.

## 2. Ramas principales

Git Flow utiliza cinco tipos de ramas:

### 2.1 Main

- Es la rama principal del proyecto.
- Contiene las versiones estables del software.
- Representa el código listo para producción.

### 2.2 Develop

- Es la rama de desarrollo.
- Integra las nuevas funcionalidades.
- Sirve como base para preparar futuras versiones.

### 2.3 Feature

- Se utiliza para desarrollar nuevas funcionalidades.
- Se crea a partir de develop.
- Sus cambios se integran nuevamente en develop.

Ejemplos: `feature/login`, `feature/registro`.

### 2.4 Release

- Se utiliza para preparar una nueva versión.
- Permite realizar pruebas y correcciones finales.
- Se integra en main y develop.

Ejemplo: `release/1.0.0`.

### 2.5 Hotfix

- Permite corregir errores urgentes.
- Se crea a partir de main.
- Sus cambios se integran en main y develop.

Ejemplo: `hotfix/error-login`.

## 3. ¿Cómo funciona Git Flow?

1. Se crea el repositorio con las ramas main y develop.
2. Los integrantes crean ramas feature desde develop.
3. Cada desarrollador trabaja en una funcionalidad independiente.
4. Se registran los cambios mediante commits.
5. Se revisan los cambios antes de integrarlos.
6. Las funcionalidades terminadas se incorporan a develop.
7. Se crea una rama release para preparar una versión.
8. La versión aprobada se integra en main y develop.
9. Los errores urgentes se corrigen mediante hotfix.

## 4. Ventajas

- Organiza el desarrollo del software.
- Facilita el trabajo colaborativo.
- Permite desarrollar varias funcionalidades.
- Mantiene separadas las versiones estables.
- Facilita la corrección de errores.

## 5. Desventajas

- Tiene una estructura de ramas compleja.
- Requiere coordinación entre los integrantes.
- Puede generar trabajo administrativo adicional.
- No es necesario para todos los proyectos pequeños.

## 6. ¿Cuándo utilizar Git Flow?

Se recomienda para proyectos que necesitan versiones planificadas, pruebas y control de calidad.

Ejemplos:

- Sistemas empresariales.
- Aplicaciones administrativas.
- Plataformas de gestión.
- Sistemas bancarios.

## 7. Aplicación colaborativa

En nuestro proyecto académico, Git permite distribuir las actividades entre tres integrantes:

- Jhonatan: coordinación y documentación de Git Flow.
- Franco: investigación y revisión de cambios.
- Flavio: investigación de otros modelos de trabajo.

Cada integrante trabaja en su propia rama y utiliza commits y Pull Requests para compartir sus modificaciones. De esta manera, el equipo puede revisar los aportes antes de integrarlos al repositorio principal.

## 8. Conclusión

Git Flow es un modelo que permite organizar el desarrollo de software mediante ramas especializadas. Facilita la colaboración, el control de versiones y la preparación de lanzamientos. Su utilización es especialmente útil en proyectos que requieren estabilidad y planificación.

## 9. Referencias bibliográficas

Atlassian. (s. f.). *Gitflow workflow*. Atlassian Git Tutorial. https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow

Chacon, S., & Straub, B. (2014). *Pro Git* (2.ª ed.). Apress. https://git-scm.com/book/es/v2

Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

GitHub. (s. f.). *About pull requests*. GitHub Docs. https://docs.github.com/en/pull-requests

GitHub. (s. f.). *About branches*. GitHub Docs. https://docs.github.com/en/pull-requests/working-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches
