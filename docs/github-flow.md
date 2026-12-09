# GitHub Flow

## ¿De qué trata?

GitHub Flow es una forma de trabajar en equipo con Git que se centra en algo muy simple: la rama `main` siempre debe estar en buen estado. Para lograrlo, nadie trabaja directamente sobre ella. Cada persona crea su propia rama, hace sus cambios ahí y, cuando termina, pide que otro compañero los revise antes de unirlos a `main`.

Scott Chacon lo propuso en 2011 como una alternativa más sencilla que Git Flow, y hoy GitHub lo explica en su documentación oficial (GitHub, s. f.).

## La idea en seis pasos

1. **Crear una rama** a partir de `main`, con un nombre que diga qué se va a hacer, por ejemplo `feature/sensor-dht22`.
2. **Hacer commits** en esa rama. Conviene que sean pequeños, con un cambio por commit.
3. **Abrir un Pull Request** (PR). Es la forma de avisar al equipo: "ya terminé, ¿pueden revisarlo?".
4. **Revisar.** Un compañero lee los cambios, deja comentarios y, si todo está bien, los aprueba.
5. **Hacer el merge.** Los cambios aprobados pasan a `main`.
6. **Borrar la rama**, porque ya cumplió su función.

## Cómo se ve en GitHub

| Paso | Qué hacemos | Dónde |
|------|-------------|-------|
| 1 | Crear la rama | Menú de ramas, escribir el nombre y elegir *Create branch* |
| 2 | Guardar cambios | *Add file* o el editor, con un mensaje de commit claro |
| 3 | Pedir revisión | *Pull requests* y luego *New pull request* |
| 4 | Revisar | Comentarios y aprobación dentro del PR |
| 5 | Unir a main | Botón *Merge pull request* |
| 6 | Limpiar | Botón *Delete branch* |

## Ejemplo con comandos

Si se trabaja desde la terminal, el recorrido sería este:

```bash
# Partir siempre desde main actualizada
git switch main
git pull

# Crear la rama de trabajo
git switch -c feature/sensor-dht22

# Guardar los cambios
git add sensor.ino
git commit -m "feat: lee DHT22"

# Subir la rama a GitHub
git push -u origin feature/sensor-dht22
```

Después se abre el Pull Request desde la página del repositorio. Cuando ya se hizo el merge, se vuelve a `main` y se actualiza con `git switch main` y `git pull`.

## ¿Y si hay un conflicto?

Pasa cuando dos personas cambian la misma línea de un archivo en ramas distintas. Git no sabe cuál versión conservar y marca el lugar así:

```
<<<<<<< HEAD
const int PIN_SENSOR = 4;
=======
const int PIN_SENSOR = 15;
>>>>>>> feature/sensor-dht22
```

La solución es abrir el archivo, decidir qué versión se queda (o mezclar las dos), borrar las líneas con `<<<<<<<`, `=======` y `>>>>>>>`, y guardar con `git add` y `git commit`. GitHub también permite hacerlo desde el propio Pull Request con el botón *Resolve conflicts* (Chacon & Straub, 2014).

## Buenas prácticas que seguimos

- **Mensajes de commit con formato:** empezamos con el tipo de cambio, como `feat:` para algo nuevo, `fix:` para un arreglo o `docs:` para documentación (Conventional Commits, 2019).
- **Commits cortos:** un cambio lógico por commit y subirlos seguido.
- **Rama `main` protegida:** que pida un Pull Request y al menos una revisión.
- **Versiones numeradas:** usamos el formato `MAJOR.MINOR.PATCH`, por ejemplo `v0.1.0` (Preston-Werner, s. f.).
- **README y `.gitignore`:** el primero explica el proyecto y el segundo evita subir cosas que no deben ir, como claves o contraseñas.

## Lo bueno

- Es fácil de aprender porque solo hay una rama permanente.
- Obliga a que otra persona revise el trabajo, lo que ayuda a detectar errores a tiempo.
- Permite integrar cambios seguido, sin esperar semanas.
- Funciona bien con GitHub Actions para ejecutar pruebas automáticas.

## Lo no tan bueno

- No tiene ramas pensadas para versiones, así que si hay que mantener varias versiones a la vez se complica.
- Depende de que `main` esté siempre estable, y eso exige disciplina en las revisiones.
- Si un Pull Request es muy grande, cuesta revisarlo bien.

## ¿Cuándo conviene?

Funciona bien en equipos pequeños o medianos, proyectos de curso y aplicaciones que se publican con frecuencia. Para software que necesita varias versiones en paralelo, otros flujos como Git Flow encajan mejor.

## Cómo lo aplicamos en este proyecto

Cada integrante del grupo trabaja en su propia rama `feature/<nombre>`, hace commits pequeños y abre un Pull Request hacia `main`. Un compañero revisa antes de aprobar el merge. Al terminar, publicamos el release `v0.1.0`.

## Referencias

- Chacon, S., & Straub, B. (2014). *Pro Git* (2.ª ed.). Apress. https://git-scm.com/book
- Chacon, S. (2011, 31 de agosto). *GitHub Flow*. https://scottchacon.com/2011/08/31/github-flow.html
- Conventional Commits. (2019). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org
- GitHub. (s. f.). *GitHub flow*. GitHub Docs. https://docs.github.com/en/get-started/using-github/github-flow
- Preston-Werner, T. (s. f.). *Semantic Versioning 2.0.0*. https://semver.org
