# Guía Avanzada de Git para Desarrolladores Senior: SOP y Mejores Prácticas

Una guía completa de flujos de trabajo avanzados de Git, liderazgo de equipo y Procedimientos Operativos Estándar para desarrolladores senior.

## Tabla de Contenidos
- [Introducción](#introducción)
- [Responsabilidades del Desarrollador Senior](#responsabilidades-del-desarrollador-senior)
- [Técnicas Avanzadas de Git](#técnicas-avanzadas-de-git)
- [Gestión de Repositorio](#gestión-de-repositorio)
- [Liderazgo en Revisión de Código](#liderazgo-en-revisión-de-código)
- [Gestión de Releases](#gestión-de-releases)
- [Git Hooks y Automatización](#git-hooks-y-automatización)
- [Resolución de Problemas y Recuperación](#resolución-de-problemas-y-recuperación)
- [Estándares y SOPs del Equipo](#estándares-y-sops-del-equipo)
- [Rendimiento y Optimización](#rendimiento-y-optimización)
- [Mejores Prácticas de Seguridad](#mejores-prácticas-de-seguridad)
- [Recuperación ante Desastres](#recuperación-ante-desastres)
- [Mentoría de Desarrolladores Junior](#mentoría-de-desarrolladores-junior)

---

## Introducción

Como desarrollador senior, no solo estás escribiendo código—estás estableciendo estándares, mentorizando miembros del equipo, gestionando releases y asegurando la salud del repositorio. Esta guía cubre técnicas avanzadas de Git y Procedimientos Operativos Estándar (SOPs) que separan a los desarrolladores senior del resto.

### Tu Rol
- **Liderazgo Técnico**: Establecer estándares y flujos de trabajo de Git
- **Guardián de Calidad de Código**: Asegurar commits y PRs de alta calidad
- **Gestor de Releases**: Coordinar y ejecutar releases
- **Mentor**: Guiar a desarrolladores junior a través de desafíos de Git
- **Solucionador de Problemas**: Manejar problemas complejos de Git y conflictos
- **Arquitecto de Procesos**: Diseñar y mejorar flujos de trabajo de desarrollo

---

## Responsabilidades del Desarrollador Senior

### Responsabilidades Diarias

**Rutina Matutina:**
```bash
# 1. Verificar resultados de CI/CD de la noche
# Revisar builds fallidos, tests rotos

# 2. Revisar PRs pendientes
# Priorizar revisiones bloqueantes/urgentes

# 3. Verificar salud del repositorio
git fetch --all --prune
git log --oneline --graph --all --decorate -20

# 4. Monitorear proliferación de ramas
git branch -r | wc -l
# Alertar si > 50 ramas remotas

# 5. Verificar alertas de seguridad
# Pestaña de Seguridad de GitHub, alertas de Dependabot
```

**Durante el Día:**
- Revisar PRs dentro de 4 horas
- Mentorizar desarrolladores junior en problemas de Git
- Aplicar estándares de mensajes de commit
- Monitorear salud del pipeline CI/CD
- Atender conflictos de merge en PRs críticos

**Antes de Fin del Día:**
- Asegurar que ningún PR esté bloqueado por ti
- Limpiar ramas obsoletas
- Actualizar al equipo sobre problemas bloqueantes
- Planear releases/merges del día siguiente

### Responsabilidades Semanales

```bash
# Lunes: Planificación de releases
- Revisar progreso de milestone
- Planear calendario de releases de la semana
- Identificar PRs riesgosos/grandes

# Miércoles: Verificación de salud de mitad de semana
- Revisar reporte de edad de ramas
- Verificar PRs abandonados
- Auditar calidad de commits recientes

# Viernes: Ejecución de release
- Crear rama de release (si aplica)
- Ejecutar proceso de release
- Actualizar documentación
- Limpiar ramas fusionadas
```

### Responsabilidades Mensuales

1. **Auditoría de Repositorio**
   - Revisar efectividad de .gitignore
   - Verificar tamaño/crecimiento del repositorio
   - Auditar uso de Git LFS
   - Revisar reglas de protección de ramas

2. **Mejora de Procesos**
   - Analizar métricas de tiempo de ciclo de PR
   - Revisar calidad de mensajes de commit
   - Actualizar documentación de SOP
   - Retrospectiva del equipo sobre flujo de trabajo Git

3. **Revisión de Seguridad**
   - Auditar uso de firma de commits
   - Revisar permisos de acceso
   - Verificar secretos filtrados (usando herramientas)
   - Actualizar políticas de seguridad

---

## Técnicas Avanzadas de Git

### Dominio de Rebase Interactivo

**Limpiando historial de commits:**
```bash
# Rebase interactivo de últimos 5 commits
git rebase -i HEAD~5

# Comandos en el editor:
# pick   = usar commit
# reword = usar commit, pero editar mensaje
# edit   = usar commit, pero parar para modificar
# squash = fusionar en commit anterior
# fixup  = como squash, pero descartar mensaje
# drop   = eliminar commit
```

**Escenario real: Limpiar rama de característica antes de merge:**
```bash
# Historial desordenado actual:
# abc123 feat: Agregar servicio de usuario
# def456 wip
# ghi789 corregir typo
# jkl012 feat: Agregar validación
# mno345 fix: Corregir validación
# pqr678 actualizar

git rebase -i HEAD~6

# Cambiar a:
pick abc123 feat: Agregar servicio de usuario
fixup def456 wip
drop ghi789 corregir typo
pick jkl012 feat: Agregar validación
fixup mno345 fix: Corregir validación
reword pqr678 actualizar

# Resultado: 2 commits limpios
# abc123 feat: Agregar servicio de usuario
# jkl012 feat: Agregar validación de usuario con manejo de errores
```

**Flujo de trabajo con autosquash:**
```bash
# Hacer un commit para corregir commit anterior
git commit --fixup abc123

# Después, autosquash durante rebase
git rebase -i --autosquash HEAD~5
# ¡Organiza automáticamente commits de fixup!
```

### Estrategias Avanzadas de Merge

**Entendiendo estrategias de merge:**
```bash
# 1. Recursive (por defecto) - merge estándar de 3 vías
git merge feature-branch

# 2. Ours - mantener nuestros cambios en conflictos
git merge -X ours feature-branch

# 3. Theirs - preferir sus cambios
git merge -X theirs feature-branch

# 4. Octopus - fusionar múltiples ramas
git merge feature-1 feature-2 feature-3

# 5. Subtree - fusionar proyecto externo
git merge -s subtree external-repo/main
```

### Cherry-Pick Como un Profesional

**Cherry-pick de rango:**
```bash
# Elegir commits desde abc123 hasta def456
git cherry-pick abc123^..def456

# Elegir sin confirmar (revisar primero)
git cherry-pick -n abc123

# Cherry-pick y modificar mensaje
git cherry-pick -e abc123
```

**Cherry-pick con resolución de conflictos:**
```bash
git cherry-pick abc123
# ¡CONFLICTO!

# Corregir conflictos
vim archivo-conflictivo.js
git add archivo-conflictivo.js
git cherry-pick --continue

# O abortar
git cherry-pick --abort
```

### Reflog: La Máquina del Tiempo

**Recuperar commits perdidos:**
```bash
# ¡Oh no! Accidentalmente hiciste reset --hard
git reset --hard HEAD~5

# Encontrar commits perdidos
git reflog
# abc123 HEAD@{0}: reset: moving to HEAD~5
# def456 HEAD@{1}: commit: feat: Característica importante

# ¡Recuperar!
git reset --hard def456
```

**Recuperar rama eliminada:**
```bash
# Accidentalmente eliminaste rama de característica
git branch -D feature/importante

# Encontrarla en reflog
git reflog | grep feature/importante
# abc123 HEAD@{10}: checkout: moving from feature/importante

# Restaurar
git checkout -b feature/importante abc123
```

### Bisect para Caza de Bugs

**Bisect automatizado:**
```bash
# Encontrar commit que introdujo bug
git bisect start
git bisect bad                    # Commit actual es malo
git bisect good v1.2.0           # v1.2.0 estaba bien

# Git hace checkout del commit del medio
# Probarlo
npm test

git bisect good   # o git bisect bad
# Repetir hasta encontrarlo

git bisect reset  # Terminado
```

**Bisect automatizado con script:**
```bash
git bisect start HEAD v1.2.0
git bisect run npm test

# Git automáticamente prueba cada commit
# ¡Encuentra el commit malo!
```

### Submódulos y Subtrees

**Submódulos de Git:**
```bash
# Agregar submódulo
git submodule add https://github.com/empresa/lib-compartida.git libs/shared

# Clonar repo con submódulos
git clone --recursive https://github.com/empresa/proyecto.git

# Actualizar submódulos
git submodule update --remote --recursive

# Eliminar submódulo
git submodule deinit libs/shared
git rm libs/shared
rm -rf .git/modules/libs/shared
```

**Git Subtree (alternativa a submódulos):**
```bash
# Agregar subtree
git subtree add --prefix=libs/shared https://github.com/empresa/lib-compartida.git main --squash

# Pull de actualizaciones
git subtree pull --prefix=libs/shared https://github.com/empresa/lib-compartida.git main --squash

# Push de cambios de vuelta
git subtree push --prefix=libs/shared https://github.com/empresa/lib-compartida.git main
```

### Worktrees para Trabajo Paralelo

**Múltiples directorios de trabajo:**
```bash
# Crear worktree para hotfix
git worktree add ../proyecto-hotfix main

# Trabajar en hotfix en paralelo
cd ../proyecto-hotfix
git checkout -b hotfix/bug-critico
# Corregir bug...
git commit -m "fix: Resolver bug crítico de pagos"
git push

# De vuelta al trabajo principal
cd ../proyecto
# Continuar trabajo de característica

# Listar worktrees
git worktree list

# Eliminar worktree
git worktree remove ../proyecto-hotfix
```

---

## Gestión de Repositorio

### SOP de Gestión de Ramas

**Estándares de Nomenclatura de Ramas:**
```bash
# Ramas de producción
main                              # Código de producción
master                            # Nombre legacy para main
develop                           # Rama de integración

# Ramas de características
feature/JIRA-123-auth-usuario    # Con referencia a ticket
feature/integracion-oauth         # Nombre descriptivo

# Ramas de mantenimiento
bugfix/corregir-redireccion-login
hotfix/bug-critico-pagos
release/v2.1.0
support/v1.x                     # Soporte a largo plazo

# Ramas temporales
spike/prueba-rendimiento          # Investigación/exploración
experiment/nueva-arquitectura     # Trabajo experimental
```

**Gestión de Ciclo de Vida de Ramas:**
```bash
# Script semanal de limpieza de ramas
#!/bin/bash

# Encontrar ramas fusionadas a main
git branch --merged main | grep -v "main\|develop" > ramas-fusionadas.txt

# Revisar y eliminar
while IFS= read -r rama; do
    echo "¿Eliminar $rama? (s/n)"
    read -r respuesta
    if [[ "$respuesta" == "s" ]]; then
        git branch -d "$rama"
        git push origin --delete "$rama"
    fi
done < ramas-fusionadas.txt

# Encontrar ramas obsoletas (sin commits en más de 30 días)
git for-each-ref --format='%(refname:short) %(committerdate:relative)' refs/heads/ | \
    grep 'months\|years' > ramas-obsoletas.txt
```

### Monitoreo de Salud del Repositorio

**Script de verificación de salud diaria:**
```bash
#!/bin/bash
# verificacion-salud-repo.sh

echo "=== Reporte de Salud del Repositorio ==="
echo "Fecha: $(date)"
echo ""

# Tamaño del repositorio
echo "Tamaño del repositorio:"
du -sh .git

# Número de ramas
echo ""
echo "Conteo de ramas:"
echo "  Local: $(git branch | wc -l)"
echo "  Remoto: $(git branch -r | wc -l)"

# Actividad reciente
echo ""
echo "Commits esta semana:"
git log --since="1 week ago" --oneline | wc -l

# Archivos grandes
echo ""
echo "Archivos más grandes en el repo:"
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  sed -n 's/^blob //p' | \
  sort --numeric-sort --key=2 --reverse | \
  head -10

# Detectar problemas potenciales
echo ""
echo "Problemas potenciales:"

# Verificar commits grandes
commits_grandes=$(git log --all --pretty=format:'%H %an' --shortstat | \
  awk '/^ [0-9]/ { files += $1; inserted += $4; deleted += $6 } 
       /^[a-f0-9]/ { if (files > 50) print files " archivos en " $0; files=0; inserted=0; deleted=0 }' | \
  head -5)

if [ -n "$commits_grandes" ]; then
    echo "⚠️  Commits grandes detectados:"
    echo "$commits_grandes"
fi

# Verificar cambios sin confirmar
if [[ -n $(git status -s) ]]; then
    echo "⚠️  Cambios sin confirmar en main/develop"
fi

# Verificar ramas no fusionadas
ramas_viejas=$(git for-each-ref --sort=committerdate refs/heads/ --format='%(refname:short) %(committerdate:relative)' | \
  grep 'month\|year' | head -5)

if [ -n "$ramas_viejas" ]; then
    echo "⚠️  Ramas obsoletas (más de 1 mes):"
    echo "$ramas_viejas"
fi

echo ""
echo "=== Fin del Reporte ==="
```

---

## Liderazgo en Revisión de Código

### SOP de Revisión de Código

**Como Revisor Principal:**

**1. Revisión Inicial (5 minutos):**
```markdown
Verificaciones rápidas:
- [ ] La descripción del PR está completa
- [ ] Vinculado a issue/ticket
- [ ] CI/CD pasando
- [ ] Sin conflictos de merge
- [ ] Tamaño razonable (<500 líneas)
- [ ] Pruebas incluidas
```

**2. Revisión Profunda (20-30 minutos):**
```markdown
Calidad de código:
- [ ] Sigue estándares de codificación
- [ ] Sin code smells
- [ ] Manejo apropiado de errores
- [ ] Consideraciones de seguridad
- [ ] Implicaciones de rendimiento

Arquitectura:
- [ ] Se ajusta a patrones existentes
- [ ] Sin complejidad innecesaria
- [ ] Niveles de abstracción apropiados
- [ ] Principios SOLID seguidos

Pruebas:
- [ ] Pruebas unitarias cubren casos extremos
- [ ] Pruebas de integración si son necesarias
- [ ] Nombres de pruebas son descriptivos
- [ ] Sin pruebas inestables

Documentación:
- [ ] Comentarios de código donde sea necesario
- [ ] Documentación de API actualizada
- [ ] README actualizado si es necesario
- [ ] Guía de migración para cambios que rompen compatibilidad
```

**3. Template de Retroalimentación:**
```markdown
## Resumen
[Resumen de una línea de los cambios]

## Retroalimentación de Revisión

### 🔴 Crítico (Debe Corregirse)
- [ ] Seguridad: Credenciales expuestas en línea 45
- [ ] Bug: Puntero nulo posible en ruta de error

### 🟡 Importante (Debería Corregirse)
- [ ] Rendimiento: Consulta N+1 en bucle de usuario
- [ ] Arquitectura: Acceso directo a DB en controlador

### 🟢 Sugerencias (Nice to Have)
- Considerar extraer esta lógica a una función helper
- Esto podría simplificarse usando desestructuración de array

### ✅ Buen Trabajo
- Excelente cobertura de pruebas
- Nombres de variables claros
- Buenos mensajes de error

## Decisión
- [ ] Aprobar
- [x] Solicitar Cambios
- [ ] Solo Comentar

## Tiempo Estimado de Re-revisión
~15 minutos después de los cambios
```

---

## Gestión de Releases

### SOP de Release

**Checklist Pre-Release (T-7 días):**
```bash
#!/bin/bash
# verificacion-pre-release.sh

echo "=== Checklist Pre-Release ==="

# 1. ¿Todas las características fusionadas?
echo "Verificando finalización de milestone..."
gh issue list --milestone "v2.1.0" --state open

# 2. ¿Todas las pruebas pasando?
echo "Verificando estado de CI..."
gh run list --branch develop --limit 5

# 3. ¿Documentación actualizada?
echo "Verificando cambios en docs..."
git diff origin/main...origin/develop -- docs/ README.md CHANGELOG.md

# 4. ¿Dependencias actualizadas?
echo "Verificando dependencias desactualizadas..."
npm outdated

# 5. ¿Vulnerabilidades de seguridad?
echo "Verificando vulnerabilidades..."
npm audit

# 6. ¿Regresión de rendimiento?
echo "Verificando tamaño de bundle..."
npm run build
ls -lh dist/

echo ""
echo "=== Elementos de Acción ==="
echo "Revisar salida anterior y atender problemas antes del release."
```

**Proceso del Día de Release:**

**Paso 1: Crear Rama de Release**
```bash
# Crear rama de release desde develop
git checkout develop
git pull origin develop
git checkout -b release/v2.1.0

# Incrementar versión
npm version minor --no-git-tag-version
# Actualiza package.json: 2.0.5 -> 2.1.0

git add package.json package-lock.json
git commit -m "chore: Incrementar versión a 2.1.0"
git push origin release/v2.1.0
```

**Paso 2: Code Freeze y Pruebas**
```bash
# Anunciar en Slack/Teams
"🚨 Code freeze para release v2.1.0
 
Rama de release: release/v2.1.0
Solo se aceptarán correcciones de bugs críticos
Período de pruebas: 2 días
Release esperado: Viernes 3 PM"

# Ejecutar suite completa de pruebas
npm test
npm run test:e2e
npm run test:integration

# Realizar pruebas manuales
# - Smoke tests en staging
# - Rutas críticas de usuario
# - Pruebas cross-browser
```

**Paso 3: Correcciones de Bugs (si es necesario)**
```bash
# Crear bugfix en rama de release
git checkout release/v2.1.0
git checkout -b bugfix/corregir-problema-critico

# Corregir el bug
git commit -m "fix: Resolver error crítico de pagos"
git push origin bugfix/corregir-problema-critico

# Crear PR a rama de release
gh pr create --base release/v2.1.0 --title "fix: Resolver error crítico de pagos"

# Después del merge, también hacer cherry-pick a develop
git checkout develop
git cherry-pick <commit-hash>
git push origin develop
```

**Paso 4: Crear Release**
```bash
# Fusionar rama de release a main
git checkout main
git pull origin main
git merge --no-ff release/v2.1.0
git push origin main

# Ejecutar release-it
npm run release -- --ci

# O manual:
git tag -a v2.1.0 -m "Release versión 2.1.0"
git push origin v2.1.0

# Crear release de GitHub
gh release create v2.1.0 \
  --title "Release v2.1.0" \
  --notes-file NOTAS_RELEASE.md

# Fusionar de vuelta a develop
git checkout develop
git merge main
git push origin develop

# Limpiar
git branch -d release/v2.1.0
git push origin --delete release/v2.1.0
```

**Paso 5: Post-Release**
```bash
# Anunciar release
"✅ ¡v2.1.0 Liberado!

📦 NPM: https://www.npmjs.com/package/proyecto/v/2.1.0
📝 Notas de Release: https://github.com/empresa/proyecto/releases/tag/v2.1.0
🚀 Desplegado a producción

Cambios clave:
- Mejoras de autenticación de usuario
- Optimizaciones de rendimiento
- Correcciones de bugs

¡Gracias a todos los contribuidores! 🎉"

# Monitorear producción
# - Verificar tasas de error
# - Monitorear métricas de rendimiento
# - Estar atento a reportes de usuarios

# Documentar cualquier problema
# Actualizar runbook si es necesario
```

### SOP de Hotfix

**Proceso de hotfix de emergencia:**
```bash
# 1. Crear rama de hotfix desde main (producción)
git checkout main
git pull origin main
git checkout -b hotfix/correccion-seguridad-critica

# 2. Corregir el problema
# ¡Mantener cambios mínimos!
git commit -m "fix: Parchear vulnerabilidad de seguridad crítica CVE-2025-1234"

# 3. Probar exhaustivamente
npm test
# Pruebas manuales en entorno similar a producción

# 4. Crear PR a main (revisión expedita)
gh pr create --base main \
  --title "HOTFIX: Vulnerabilidad de seguridad crítica" \
  --label "priority:critical,hotfix"

# 5. Después de aprobación, fusionar y liberar inmediatamente
git checkout main
git merge --no-ff hotfix/correccion-seguridad-critica
git push origin main

# 6. Crear release de hotfix
npm version patch  # 2.1.0 -> 2.1.1
git tag -a v2.1.1 -m "Hotfix: Parche de vulnerabilidad de seguridad"
git push origin v2.1.1
gh release create v2.1.1 --title "Hotfix v2.1.1" --notes "Parche de seguridad"

# 7. Desplegar inmediatamente
# Disparar despliegue a producción

# 8. Fusionar a develop
git checkout develop
git merge main
git push origin develop

# 9. Limpiar
git branch -d hotfix/correccion-seguridad-critica

# 10. Post-mortem (dentro de 24 horas)
# Documentar qué pasó, por qué, y cómo prevenir
```

---

## Git Hooks y Automatización

### Hooks de Git Esenciales

**Hook pre-commit (`.husky/pre-commit`):**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

echo "🔍 Ejecutando verificaciones pre-commit..."

# 1. Lintear archivos preparados
npx lint-staged

# 2. Verificar console.logs
if git diff --cached | grep -E "console\.(log|debug|info)"; then
    echo "❌ Se encontraron declaraciones console. Elimínalas antes de confirmar."
    exit 1
fi

# 3. Verificar TODOs en archivos preparados
if git diff --cached | grep -E "TODO|FIXME"; then
    echo "⚠️  Se encontraron comentarios TODO/FIXME. Crea issues para ellos."
    # Solo advertencia, no bloquear
fi

# 4. Verificar tamaños de archivo
archivos_grandes=$(git diff --cached --name-only | xargs ls -l 2>/dev/null | awk '$5 > 1048576 {print $9, $5}')
if [ -n "$archivos_grandes" ]; then
    echo "❌ Archivos grandes detectados (>1MB). Usar Git LFS:"
    echo "$archivos_grandes"
    exit 1
fi

echo "✅ Verificaciones pre-commit pasadas"
```

**Hook commit-msg (`.husky/commit-msg`):**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Forzar commits convencionales
npx commitlint --edit $1

# Verificaciones personalizadas adicionales
mensaje_commit=$(cat "$1")

# Verificar referencia a ticket (opcional)
if [[ ! "$mensaje_commit" =~ JIRA-[0-9]+ ]] && [[ ! "$mensaje_commit" =~ chore|docs ]]; then
    echo "⚠️  No se encontró referencia a ticket JIRA. Considera agregarla."
    # Solo advertencia
fi

# Verificar longitud mínima
if [ ${#mensaje_commit} -lt 20 ]; then
    echo "❌ Mensaje de commit demasiado corto. Proporciona más contexto."
    exit 1
fi
```

**Hook pre-push (`.husky/pre-push`):**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

echo "🧪 Ejecutando verificaciones pre-push..."

# 1. Ejecutar pruebas
npm test -- --coverage --passWithNoTests

if [ $? -ne 0 ]; then
    echo "❌ Las pruebas fallaron. Corrígelas antes de empujar."
    exit 1
fi

# 2. Verificar secretos
if git diff origin/$(git branch --show-current) | grep -E "(api_key|password|secret|token)" -i; then
    echo "⚠️  Posibles secretos detectados. ¡Revisa cuidadosamente!"
    read -p "¿Continuar? (s/n) " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Ss]$ ]]; then
        exit 1
    fi
fi

# 3. Verificación de lint
npm run lint

echo "✅ Verificaciones pre-push pasadas"
```

---

## Resolución de Problemas y Recuperación

### Resolución Avanzada de Conflictos

**Merge complejo de tres vías:**
```bash
# Entender el conflicto
git log --merge --left-right --oneline

# Ver todas las versiones
git show :1:archivo.txt  # Ancestro común
git show :2:archivo.txt  # Nuestro (rama actual)
git show :3:archivo.txt  # Suyo (rama a fusionar)

# Usar mergetool para conflictos complejos
git mergetool --tool=vimdiff
# O: meld, kdiff3, p4merge

# Aceptar archivo completo de un lado
git checkout --ours archivo.txt
git checkout --theirs archivo.txt
```

**Conflictos de archivos binarios:**
```bash
# Conflicto en archivo binario (imagen, PDF, etc.)
# Elegir una versión
git checkout --ours imagen.png
git add imagen.png

# O mantener ambas
git checkout --ours imagen.png
mv imagen.png imagen-nuestro.png
git checkout --theirs imagen.png
mv imagen.png imagen-suyo.png
# Decidir manualmente después
```

---

## Estándares y SOPs del Equipo

### SOP de Configuración de Repositorio

**Checklist de nuevo repositorio:**
```markdown
## Inicialización de Repositorio

### Paso 1: Crear Repositorio
- [ ] Crear repo en GitHub/GitLab
- [ ] Elegir visibilidad (público/privado)
- [ ] Agregar descripción
- [ ] Agregar topics/tags

### Paso 2: Estructura Inicial
```bash
# Inicializar repo
git init
git branch -M main

# Crear estructura de directorios
mkdir -p src tests docs .github/workflows

# Crear archivos esenciales
touch README.md
touch .gitignore
touch .gitattributes
touch LICENSE
touch CONTRIBUTING.md
touch CODE_OF_CONDUCT.md
touch SECURITY.md
```

### Paso 3: Archivos de Configuración
```bash
# .gitignore
node_modules/
.env
.env.local
dist/
build/
*.log
.DS_Store

# .gitattributes
* text=auto
*.js text eol=lf
*.jsx text eol=lf
*.json text eol=lf
*.md text eol=lf
*.yml text eol=lf
```

### Paso 4: Protección de Ramas
- [ ] Proteger rama main
- [ ] Requerir revisiones de PR (2 aprobaciones)
- [ ] Requerir verificaciones de estado
- [ ] Requerir ramas actualizadas
- [ ] Habilitar resolución de conversación

### Paso 5: Configuración de CI/CD
- [ ] Crear workflows de GitHub Actions
- [ ] Configurar pruebas automatizadas
- [ ] Configurar linting
- [ ] Configurar despliegue
```

---

## Mejores Prácticas de Seguridad

### Firma de Commits

**Configurar firma GPG:**
```bash
# Generar clave GPG
gpg --full-generate-key

# Listar claves
gpg --list-secret-keys --keyid-format=long

# Configurar Git
git config --global user.signingkey TU_ID_DE_CLAVE
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# Firmar commits
git commit -S -m "feat: Agregar commit firmado"

# Verificar firmas
git log --show-signature
```

**Firma de commits SSH (enfoque moderno):**
```bash
# Usar clave SSH para firma
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

---

## Mentoría de Desarrolladores Junior

### Enseñar Git Efectivamente

**Semana 1: Fundamentos**
```markdown
## Temas
- Modelo mental de Git (directorio trabajo, preparación, repo)
- Comandos básicos (add, commit, push, pull)
- Conceptos básicos de ramas
- Leer git status

## Ejercicio Práctico
1. Crear rama de característica
2. Hacer cambios
3. Preparar y confirmar
4. Empujar al remoto
5. Crear PR

## Errores Comunes a Vigilar
- Confirmar directamente a main
- No hacer pull antes de push
- Mensajes de commit poco claros
- Confirmar demasiado de una vez
```

**Semana 2: Ramificación y Fusión**
```markdown
## Temas
- Flujo de trabajo de rama de característica
- Conflictos de merge
- Mantener ramas sincronizadas
- Proceso de PR

## Ejercicio
1. Crear rama desde develop
2. Mientras tanto, simular compañero fusionando a develop
3. Actualizar rama de característica
4. Resolver conflictos
5. Completar PR

## Momentos de Enseñanza
- Mostrar cómo leer marcadores de conflicto
- Demostrar `git log --graph`
- Practicar resolución de conflictos reales
```

**Semana 3: Conceptos Avanzados**
```markdown
## Temas
- Rebase interactivo
- Cherry-pick
- Stash
- Conceptos básicos de reflog

## Ejercicio
1. Limpiar historial de commits desordenado
2. Hacer cherry-pick de corrección específica
3. Usar stash para cambio de contexto
4. Recuperar commit "perdido"

## Escenarios del Mundo Real
- "Confirmé en la rama equivocada"
- "Necesito deshacer mi último commit"
- "Necesito cambios de otra rama"
```

---

## Apéndice: Referencia Rápida de SOP

### Checklist Diario
```
Mañana:
☐ Verificar estado de CI/CD
☐ Revisar PRs pendientes
☐ Verificar alertas de seguridad

Durante el Día:
☐ Revisar PRs dentro de 4 horas
☐ Mentorizar juniors según sea necesario
☐ Monitorear salud del pipeline

Antes de Fin del Día:
☐ Desbloquear PRs pendientes
☐ Limpiar ramas obsoletas
☐ Actualizar equipo sobre bloqueadores
```

### Checklist Semanal
```
Lunes:
☐ Revisar backlog de sprint
☐ Planear calendario de releases
☐ Identificar cambios riesgosos

Miércoles:
☐ Verificación de salud de mitad de semana
☐ Revisar edad de ramas
☐ Verificar PRs abandonados

Viernes:
☐ Ejecutar releases
☐ Limpiar ramas fusionadas
☐ Actualizar documentación
```

### Checklist Mensual
```
☐ Auditoría de repositorio
☐ Revisión de mejora de procesos
☐ Auditoría de seguridad
☐ Retrospectiva del equipo
☐ Actualizar SOPs
```

---

## Conclusión

Los desarrolladores senior son la columna vertebral de la higiene de Git y la salud del repositorio. Tu experiencia, estándares y mentoría dan forma a cómo todo el equipo trabaja con Git.

### Puntos Clave

1. **Liderar con el Ejemplo**: Tus commits, PRs y revisiones establecen el estándar
2. **Automatizar sin Piedad**: Usar hooks, CI/CD y herramientas para aplicar estándares
3. **Documentar Todo**: Los SOPs previenen errores e incorporan nuevos miembros
4. **Mentorizar Constantemente**: Construir grandes usuarios de Git es responsabilidad de un senior
5. **Permanecer Vigilante**: Las auditorías regulares previenen problemas antes de que comiencen

### Mejora Continua

- Revisar y actualizar SOPs trimestralmente
- Mantenerse actualizado con características y mejores prácticas de Git
- Recopilar retroalimentación del equipo sobre flujos de trabajo
- Medir y optimizar métricas clave (tiempo de ciclo de PR, calidad de commits, etc.)
- Compartir aprendizajes con la comunidad más amplia

### Pensamientos Finales

Ser desarrollador senior significa ser responsable de más que solo código—eres responsable de la salud del repositorio, la eficiencia del equipo y el crecimiento de desarrolladores junior. Usa esta guía como base, pero siempre adapta a las necesidades específicas de tu equipo.

Recuerda: **Los grandes desarrolladores senior hacen que todos a su alrededor sean mejores en Git.**

---

*¿Preguntas? ¿Mejoras? Este es un documento vivo. ¡Contribuye con tus aprendizajes!*
