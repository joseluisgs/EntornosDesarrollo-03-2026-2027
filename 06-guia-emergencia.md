- [6. Guía de emergencia Git](#6-guía-de-emergencia-git)
  - [6.1. La regla de oro](#61-la-regla-de-oro)
  - [6.2. Diagrama de decisión](#62-diagrama-de-decisión)
  - [6.3. Niveles de dificultad](#63-niveles-de-dificultad)
  - [6.4. Escenario 1: mensaje de commit mal](#64-escenario-1-mensaje-de-commit-mal)
  - [6.5. Escenario 2: commit con contenido mal](#65-escenario-2-commit-con-contenido-mal)
  - [6.6. Escenario 3: etiqueta mal creada (local)](#66-escenario-3-etiqueta-mal-creada-local)
  - [6.7. Escenario 4: trabajaste en rama equivocada](#67-escenario-4-trabajaste-en-rama-equivocada)
  - [6.8. Escenario 5: etiqueta mal creada (remota)](#68-escenario-5-etiqueta-mal-creada-remota)
  - [6.9. Escenario 6: fusión por error (local)](#69-escenario-6-fusión-por-error-local)
  - [6.10. Escenario 7: push con datos equivocados](#610-escenario-7-push-con-datos-equivocados)
  - [6.11. Escenario 8: fusión por error (remota)](#611-escenario-8-fusión-por-error-remota)
  - [6.12. Escenario 9: PR aceptada por error](#612-escenario-9-pr-aceptada-por-error)


# 6. Guía de emergencia Git

> 💡 **Punto de partida:** "¡He hecho algo mal en Git! ¿Qué hago?" Esta guía te dice exactamente qué comando ejecutar según QUÉ has hecho mal y DÓNDE está el error. Siempre de más fácil a más difícil.

> 🔗 **Conexión:** Esta guía usa los conceptos vistos en los Puntos 01-05. Si no entiendes un comando, vuelve al punto donde se explicó.

**Objetivos de aprendizaje:**

- Identificar el nivel de error según dónde se haya propagado
- Elegir el comando correcto para deshacer cada tipo de error
- Entender por qué cuanto más se propaga, más difícil es solucionarlo

## 6.1. La regla de oro

> ⚠️ **Cuanto más tarde en darte cuenta del error y más se propague hacia arriba, más difícil es solucionarlo.**

Piensa en Git como una escalera. Cada paso que subes (add → commit → push → PR → merge) es más difícil de bajar:

```mermaid
flowchart TD
    A["1. Working Tree<br/>Sin git add"] -->|Fácil| B["2. Staging<br/>Sin git commit"]
    B -->|Fácil| C["3. Commit local<br/>Sin git push"]
    C -->|Media| D["4. Push a GitHub<br/>Sin merge"]
    D -->|Difícil| E["5. Merge en main<br/>Compartido"]
    E -->|Muy difícil| F["6. Desplegado<br/>Producción"]

    style A fill:#4CAF50,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#2196F3,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#f44336,color:#fff
    style F fill:#9C27B0,color:#fff
```

> 💡 **¿Por qué?** Porque cada paso propaga el error a más personas y sistemas. En el nivel 1, solo tú sabes que has hecho algo mal. En el nivel 6, todo el equipo y los clientes ven tu error.

## 6.2. Diagrama de decisión

¿Qué hacer según dónde esté el error?

```mermaid
flowchart TD
    A[¡Error en Git!] --> B{¿Está solo en<br/>Working Tree?}
    B -->|Sí, sin git add| C[git restore archivo]
    B -->|No| D{¿Está en<br/>Staging?}
    D -->|Sí, sin commit| E[git restore --staged archivo]
    D -->|No, ya hay commit| F{¿Está compartido?<br/>push, PR o mergeado}
    F -->|No, solo local| G{¿Qué nivel<br/>deshago?}
    G -->|Solo el commit| H[git reset --soft HEAD~1]
    G -->|Commit + staging| I[git reset --mixed HEAD~1]
    G -->|TODO| J[git reset --hard HEAD~1]
    F -->|Sí, compartido| K{¿Ya está<br/>mergeado en main?}
    K -->|No, solo push| L[git push --force-with-lease]
    K -->|Sí, mergeado| M[git revert HEAD]

    style C fill:#4CAF50,color:#fff
    style E fill:#4CAF50,color:#fff
    style H fill:#2196F3,color:#fff
    style I fill:#FF9800,color:#fff
    style J fill:#f44336,color:#fff
    style L fill:#FF9800,color:#fff
    style M fill:#4CAF50,color:#fff
```

## 6.3. Niveles de dificultad

| Nivel | Nivel de fallo | Dónde está el error | Herramienta | Dificultad |
|-------|----------------|---------------------|-------------|------------|
| 1 | Mínimo | Working Tree (sin add) | `git restore` | Trivial |
| 2 | Mínimo | Staging (sin commit) | `git restore --staged` | Trivial |
| 3 | Bajo | Commit local (sin push) | `git reset` | Fácil |
| 4 | Medio | Push local (sin merge) | `git push --force-with-lease` | Media |
| 5 | Alto | Push compartido (sin merge) | `git revert` | Alta |
| 6 | Muy alto | Mergeado en main | `git revert` | Alta |
| 7 | Crítico | Desplegado en producción | `git revert` + hotfix | Muy alta |

> 💡 **Consejo:** Si descubres el error en el **nivel 1-3** (trabajo local), la solución es fácil y segura. Si llegas al **nivel 4-7** (compartido), necesitas `git revert` y paciencia.

## 6.4. Escenario 1: mensaje de commit mal

**Nivel de fallo:** Mínimo 💩

**Qué pasó:** Pusiste un mensaje que no toca ("fix", "asdf", "test").
**Dónde estás:** Commit local.

**Por qué estos pasos:** `git commit --amend` modifica el último commit SIN crear uno nuevo. Es la forma más limpia de corregir un mensaje porque no ensucia el historial con commits de "corrección".

**Solución:**
```bash
git commit --amend -m "feat: añadir menú de cafetería"
```

```mermaid
gitGraph
    commit id: "Commit con mensaje mal"
    commit id: "Mensaje corregido con amend" tag: "mismo hash"
```

> 💡 **Si ya lo subiste:** `git push --force-with-lease` (solo si no hay otros trabajando en esa rama).

## 6.5. Escenario 2: commit con contenido mal

**Nivel de fallo:** Bajo 💩💩

**Qué pasó:** Commiteaste un archivo que no tocaba o con cambios erróneos.
**Dónde estás:** Commit local, sin push.

**Por qué estos pasos:** `git reset --soft HEAD~1` mueve el puntero HEAD un commit atrás PERO mantiene los cambios en staging. Así puedes corregir y volver a confirmar sin perder nada. Es como si el commit nunca hubiera existido.

**Solución:**
```bash
# Opción A: Mantener cambios en staging (recomendado)
git reset --soft HEAD~1
# Corregir el archivo
git add .
git commit -m "feat: archivo correcto"

# Opción B: Descartar cambios y volver al commit anterior
git reset --hard HEAD~1
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B: commit mal" tag: "se elimina"
    commit id: "C: commit correcto"
```

## 6.6. Escenario 3: etiqueta mal creada (local)

**Nivel de fallo:** Mínimo 💩

**Qué pasó:** Creaste un tag `v1.0` en vez de `v1.0.0`.
**Dónde estás:** Tag local, sin push.

**Por qué estos pasos:** Los tags locales se borran con `git tag -d` (seguro). Si no lo has subido, es como si nunca hubiera existido.

**Solución:**
```bash
git tag -d v1.0
git tag -a v1.0.0 -m "Versión 1.0.0 estable"
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit tag: "v1.0.0"
```

## 6.7. Escenario 4: trabajaste en rama equivocada

**Nivel de fallo:** Bajo 💩💩

**Qué pasó:** Hacías los cambios en `main` en vez de en `feature/login`.
**Dónde estás:** Rama equivocada.

**Por qué estos pasos:** Aquí hay que separar dos casos, porque no se resuelven igual.

**Caso A — los cambios están sin confirmar (todavía no hay commit):** `git stash` recoge temporalmente lo que está sin commit. Después cambias de rama y lo recuperas con `git stash pop`. Es como meter los papeles en un cajón temporal mientras ordenas la mesa.

**Solución:**
```bash
# Guardar cambios temporalmente
git stash push -m "Cambios que van a feature/login"

# Cambiar a la rama correcta
git checkout feature/login

# Recuperar cambios
git stash pop

# Ahora sí, confirmar
git add .
git commit -m "feat: login"
```

**Caso B — los commits ya están hechos en `main`:** aquí el stash no sirve de nada, porque solo recoge cambios sin confirmar y no trabaja con commits. Lo que hay que hacer es trasladar esos commits a la rama correcta y después limpiar `main`. Fíjate en que **no hace falta volver a hacer el trabajo**: el `cherry-pick` los mueve tal cual, con su mensaje y su fecha.

**Solución:**
```bash
# 1. Primero se rescatan los commits
git checkout feature/login
git cherry-pick main~2..main

# 2. Después se limpia main
git checkout main
git reset --hard HEAD~2
```

⚠️ **El orden importa:** primero se rescata y luego se limpia. Si haces el `reset` al revés, los commits se quedan sin ninguna rama que apunte a ellos y tendrías que ir a buscarlos por el `reflog`.

⚠️ **Solo si `main` no está subida:** si ya está en el remoto y otros la han visto, usa `git revert` en lugar de `git reset`, porque el `reset` reescribe una historia que ya es de todos.

```mermaid
gitGraph
    commit id: "main antes"
    branch feature/login
    checkout feature/login
    commit id: "Cambios correctos aquí"
    checkout main
```

> 💡 **Truco para no liarte:** el stash es el cajón donde dejas los papeles sin archivar; los commits ya hechos no van al cajón, se llevan de sitio con `cherry-pick`.

## 6.8. Escenario 5: etiqueta mal creada (remota)

**Nivel de fallo:** Medio 💩💩💩

**Qué pasó:** Subiste un tag erróneo a GitHub.
**Dónde estás:** Tag en GitHub.

**Por qué estos pasos:** Primero borras el local (`git tag -d`), luego lo borras del remoto (`git push --delete`). Si solo borras el local, el remoto sigue ahí. Es como borrar una foto de tu móvil pero no de Instagram.

**Solución:**
```bash
# Borrar tag local
git tag -d v1.0

# Borrar tag del remoto
git push origin --delete v1.0

# Crear el correcto
git tag -a v1.0.0 -m "Versión 1.0.0"
git push origin v1.0.0
```

## 6.9. Escenario 6: fusión por error (local)

**Nivel de fallo:** Medio 💩💩💩

**Qué pasó:** Fusionaste `feature/X` en `main` sin querer, sin push.
**Dónde estás:** Merge local.

**Por qué estos pasos:** `git reset --hard HEAD~1` mueve el puntero HEAD un commit atrás y borra todo. Es destructivo pero seguro SI NO LO HAS SUBIDO. Como el merge es un solo commit, borrarlo es como si nunca hubiera pasado.

**Solución:**
```bash
# Deshacer el último commit de merge
git reset --hard HEAD~1
```

> ⚠️ **Cuidado:** Si usaste `git merge --no-ff`, `HEAD~1` es el commit de merge. Si fue fast-forward, necesitas identificar el hash anterior con `git log --oneline`.

## 6.10. Escenario 7: push con datos equivocados

**Nivel de fallo:** Alto 💩💩💩💩

**Qué pasó:** Subiste commits que no corresponden a esa rama.
**Dónde estás:** Push a GitHub.

**Por qué estos pasos:** Si nadie más ha hecho pull de esos commits, puedes usar `git push --force-with-lease` para sobrescribir el remoto. Si alguien ya los tiene, necesitas `git revert` para crear commits inversos. `--force-with-lease` es más seguro que `--force` porque verifica que nadie más ha subido cambios.

**Solución local (sin merge):**
```bash
git reset --hard HEAD~N   # N = número de commits a deshacer
git push --force-with-lease
```

**Solución compartida:**
```bash
# Para cada commit malo
git revert <hash-del-commit>
git push
```

## 6.11. Escenario 8: fusión por error (remota)

**Nivel de fallo:** Muy alto 💩💩💩💩💩

**Qué pasó:** Ya subiste el merge a GitHub.
**Dónde estás:** Merge compartido.

**Por qué estos pasos:** `git revert -m 1` crea un commit que deshace el merge SIN BORRAR el historial. Es la ÚNICA forma segura de deshacer un merge compartido. `git reset` borraría commits que otros tienen, rompiendo su trabajo.

**Solución:**
```bash
# Revertir el merge (MANTENER el historial)
git revert -m 1 <hash-del-merge>
git push
```

> ⚠️ **NUNCA uses `git reset` en código compartido.** Solo `git revert` es seguro.

## 6.12. Escenario 9: PR aceptada por error

**Nivel de fallo:** Crítico 💩💩💩💩💩

**Qué pasó:** Fusionaste un PR que no debías en `main`.
**Dónde estás:** Merge en GitHub.

**Por qué estos pasos:** Es igual al escenario 8. `git revert -m 1` crea un commit inverso. En GitHub, el propio botón "Revert" hace esto automáticamente creando un PR de revert.

**Solución:**
```bash
# Revertir el merge
git revert -m 1 <hash-del-merge>
git push
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "Merge PR #42" tag: "se revierte"
    commit id: "Revert: PR #42"
```

> 💡 **En GitHub:** Ve al commit de merge → "Revert" → crea automáticamente un PR de revert.

> 💡 **Buenas Prácticas:**
> - **Siempre usa `git revert` en código compartido**, nunca `git reset`. `revert` crea un commit inverso sin romper el historial de otros.
> - **Aprende a leer el nivel de error antes de actuar.** Si estás en nivel 1-3 (local), la solución es fácil y segura. Si llegaste al nivel 4-7, necesitas planificar.
> - **Usa `--force-with-lease` en vez de `--force`.** Verifica que nadie más ha subido cambios antes de sobrescribir.
> - **Practica los escenarios de error** en un repositorio temporal. Saber qué hacer bajo presión es clave para el examen y para la vida real.

📌 **Ejemplo real:** En equipos de desarrollo profesional, los errores de merge compartido o PR aceptada por error son habituales. GitHub incluso tiene un botón "Revert" en la interfaz que ejecuta `git revert -m 1` automáticamente, creando un PR de reversión. Empresas como Spotify o Amazon usan esta práctica como parte de su proceso de release management.

**Resumen del punto:**

| Error | Nivel de fallo | Local | Compartido en GitHub |
|-------|----------------|-------|----------------------|
| Mensaje mal | Mínimo 💩 | `git commit --amend` | `git commit --amend` + `--force-with-lease` |
| Contenido mal | Bajo 💩💩 | `git reset --soft/--hard` | `git revert` |
| Tag mal | Mínimo 💩 | `git tag -d` | `git tag -d` + `git push --delete` |
| Fusión por error | Medio 💩💩💩 | `git reset --hard HEAD~1` | `git revert -m 1` |
| Rama equivocada | Bajo 💩💩 | `git stash` + `git checkout` | `git cherry-pick` + `git reset` |
| Push equivocado | Alto 💩💩💩💩 | `git reset --hard` + `--force-with-lease` | `git revert` |
| PR aceptada por error | Crítico 💩💩💩💩💩 | `git revert` | `git revert -m 1` |

**¿Qué viene después?**

En la **UD04: Diseño Orientado a Objetos: Diagrama de Clases** aprenderás a modelar sistemas con diagramas UML. Los conceptos de ramas y merges serán útiles para versionar diferentes iteraciones de tus diseños.

| Tema de la UD actual | Se usa en la siguiente UD para |
|----------------------|-------------------------------|
| Deshacer errores | Recuperar versiones de diagramas borrados |
| Ramas y merges | Explorar alternativas de diseño en paralelo |
| Revert vs reset | Mantener historial limpio de diseño |
