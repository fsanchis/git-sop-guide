# Guía de Git para Desarrolladores Junior: Colaboración en Empresa

Una guía práctica para dominar Git en un entorno profesional de equipo.

## Tabla de Contenidos
- [Introducción](#introducción)
- [Conceptos Esenciales de Git](#conceptos-esenciales-de-git)
- [Flujo de Trabajo Básico](#flujo-de-trabajo-básico)
- [Estrategia de Ramas](#estrategia-de-ramas)
- [Commits Convencionales](#commits-convencionales)
- [Validación de Commits](#validación-de-commits)
- [Operaciones Diarias con Git](#operaciones-diarias-con-git)
- [Escenarios del Mundo Real](#escenarios-del-mundo-real)
- [Mejores Prácticas de GitHub](#mejores-prácticas-de-github)
- [Gestión de Releases y Versionado](#gestión-de-releases-y-versionado)
- [Mejores Prácticas](#mejores-prácticas)
- [Errores Comunes y Cómo Corregirlos](#errores-comunes-y-cómo-corregirlos)
- [Referencia Rápida](#referencia-rápida)

---

## Introducción

En una empresa, colaborarás con múltiples desarrolladores en la misma base de código. Esta guía se enfoca en **colaboración directa** dentro de un repositorio compartido—sin necesidad de forks. Aprenderás a trabajar eficientemente con tu equipo evitando problemas comunes.

### Qué Aprenderás
- Cómo trabajar con ramas de características
- Gestionar conflictos de merge como un profesional
- Mantener tu código sincronizado con el equipo
- Recuperarte de errores comunes
- Escenarios reales que enfrentarás cada día

---

## Conceptos Esenciales de Git

### Los Tres Estados
Tus archivos pueden estar en tres estados:
- **Modificado**: Cambiado pero no preparado
- **Preparado**: Marcado para ir en tu próximo commit
- **Confirmado**: Almacenado de forma segura en tu repositorio local

### Áreas Clave
```
Directorio de Trabajo → Área de Preparación → Repositorio Local → Repositorio Remoto
      (editar)              (git add)           (git commit)        (git push)
```

### Ramas
Piensa en las ramas como universos paralelos para tu código. Creas una rama para trabajar en una característica sin afectar la base de código principal.

---

## Flujo de Trabajo Básico

### 1. Clonar el Repositorio (Solo la Primera Vez)
```bash
git clone https://github.com/empresa/proyecto.git
cd proyecto
```

### 2. Verificar tu Estado Actual
```bash
git status
```
**Caso de uso**: Antes de empezar a trabajar, siempre verifica en qué rama estás y si tienes cambios sin confirmar.

### 3. Actualizar tu Repositorio Local
```bash
git fetch origin
git pull origin main
```
**Caso de uso**: Cada mañana antes de empezar a trabajar, sincroniza con los últimos cambios del equipo.

### 4. Crear una Rama de Característica
```bash
git checkout -b feature/agregar-autenticacion-usuario
```
**Convenciones de nomenclatura**:
- `feature/` - Nuevas características
- `bugfix/` - Corrección de bugs
- `hotfix/` - Correcciones urgentes de producción
- `refactor/` - Mejoras de código

### 5. Hacer tus Cambios
Edita archivos, escribe código, luego:
```bash
git status                    # Ver qué cambió
git add .                     # Preparar todos los cambios
# O
git add src/auth.js          # Preparar archivos específicos
```

### 6. Confirmar tus Cambios
```bash
git commit -m "feat: Agregar autenticación de usuario con JWT"
```

**Buenos mensajes de commit** (siguiendo Commits Convencionales):
- `feat: Agregar endpoint de login`
- `fix: Resolver pérdida de memoria en procesador de datos`
- `refactor: Simplificar lógica de validación de usuario`
- `docs: Actualizar documentación de API`
- `test: Agregar pruebas de integración para flujo de autenticación`
- `chore(deps): Actualizar dependencias a las últimas versiones`

**Malos mensajes de commit**:
- `cosas` (sin tipo, no descriptivo)
- `arreglado` (sin tipo, poco claro qué se arregló)
- `actualizaciones` (sin tipo, demasiado vago)
- `Agregada nueva característica` (capitalización incorrecta, sin tipo)

💡 ¡Consulta la sección [Commits Convencionales](#commits-convencionales) para directrices detalladas!

### 7. Enviar al Remoto
```bash
git push origin feature/agregar-autenticacion-usuario
```

### 8. Crear un Pull Request
Ve a tu plataforma Git (GitHub, GitLab, Bitbucket) y crea un Pull Request (PR) para revisión de código.

---

## Estrategia de Ramas

La mayoría de empresas usan **Git Flow** o una versión simplificada:

```
main (código listo para producción)
  ↑
develop (rama de integración)
  ↑
feature/tu-caracteristica (tu trabajo)
```

### Configuración Típica de Empresa

```bash
# Ramas principales (protegidas)
main        # Código de producción, etiquetado con versiones
develop     # Próximo release, rama de integración

# Ramas de soporte (temporales)
feature/*   # Nuevas características
bugfix/*    # Correcciones no urgentes
hotfix/*    # Correcciones urgentes de producción
```

---

## Commits Convencionales

La mayoría de empresas modernas usan **Commits Convencionales** - un formato estandarizado para mensajes de commit que hace que el historial del proyecto sea legible y habilita herramientas automatizadas.

### El Formato

```
<tipo>(<alcance>): <asunto>

<cuerpo>

<pie>
```

### Partes Requeridas

**Tipo** (requerido): Describe el tipo de cambio
- `feat`: Una nueva característica
- `fix`: Una corrección de bug
- `docs`: Cambios en documentación
- `style`: Cambios de estilo de código (formato, punto y coma faltante, etc.)
- `refactor`: Cambios de código que no corrigen bugs ni agregan características
- `perf`: Mejoras de rendimiento
- `test`: Agregar o actualizar pruebas
- `chore`: Tareas de mantenimiento (dependencias, configuración, etc.)
- `ci`: Cambios en configuración CI/CD
- `build`: Cambios en sistema de build o dependencias externas
- `revert`: Revertir un commit anterior

**Asunto** (requerido): Descripción corta (50 caracteres o menos)
- Usar modo imperativo ("Agregar" no "agregado" o "agrega")
- Capitalizar primera letra
- Sin punto al final

### Partes Opcionales

**Alcance** (opcional): El área del código afectada
```bash
feat(auth): Agregar validación de token JWT
fix(api): Resolver timeout en endpoint de usuario
refactor(database): Optimizar rendimiento de consultas
```

**Cuerpo** (opcional): Explicación detallada
- Envolver a 72 caracteres
- Explicar *qué* y *por qué*, no *cómo*

**Pie** (opcional): Cambios que rompen compatibilidad y referencias a issues
```bash
BREAKING CHANGE: El endpoint /users ahora requiere autenticación
Closes #123
Refs #456
```

### Ejemplos Reales

#### Commits Simples
```bash
# Agregar una característica
git commit -m "feat: Agregar funcionalidad de login de usuario"

# Corregir un bug
git commit -m "fix: Resolver puntero nulo en procesamiento de pagos"

# Actualizar documentación
git commit -m "docs: Actualizar guía de autenticación API"

# Refactorizar código
git commit -m "refactor: Simplificar lógica de validación"

# Mejora de rendimiento
git commit -m "perf: Optimizar consultas de base de datos para búsqueda de usuarios"
```

#### Con Alcance
```bash
git commit -m "feat(auth): Implementar integración OAuth2"
git commit -m "fix(ui): Corregir alineación de botón en móvil"
git commit -m "test(api): Agregar pruebas unitarias para controlador de usuario"
git commit -m "chore(deps): Actualizar React a v18.2.0"
```

#### Con Cuerpo y Pie
```bash
git commit -m "feat(payments): Agregar integración de pagos Stripe

Integrar SDK de Stripe para manejar pagos con tarjeta de crédito.
Agregar manejador de webhook de pagos para confirmaciones asíncronas.
Implementar lógica de reintentos para intentos de pago fallidos.

Closes #234"
```

#### Cambios que Rompen Compatibilidad
```bash
git commit -m "feat(api): Migrar a API REST v2

BREAKING CHANGE: Todos los endpoints de API ahora requieren prefijo /v2/.
La API v1 será deprecada el 2025-12-31.

Guía de migración: docs/api-v2-migration.md

Closes #567"
```

### ¿Por Qué Commits Convencionales?

1. **Generación Automática de Changelog**: Las herramientas pueden generar changelogs automáticamente
   ```
   ## v2.1.0
   ### Características
   - Agregar funcionalidad de login de usuario
   - Implementar integración OAuth2
   
   ### Correcciones de Bugs
   - Resolver puntero nulo en procesamiento de pagos
   - Corregir alineación de botón en móvil
   ```

2. **Versionado Semántico**: Determinar automáticamente incrementos de versión
   - `feat:` → Incremento de versión menor (1.0.0 → 1.1.0)
   - `fix:` → Incremento de versión de parche (1.0.0 → 1.0.1)
   - `BREAKING CHANGE:` → Incremento de versión mayor (1.0.0 → 2.0.0)

3. **Mejor Historial**: Fácil de escanear y entender qué cambió
   ```bash
   git log --oneline
   abc123 feat(auth): Agregar validación JWT
   def456 fix(api): Resolver problema de timeout
   ghi789 docs: Actualizar README
   ```

4. **Mejor Colaboración**: Todo el equipo sigue el mismo formato

### Árbol de Decisión Rápido

```
¿Agregaste una nueva característica? → feat: Agregar...
¿Corregiste un bug? → fix: Resolver/Corregir...
¿Cambiaste documentación? → docs: Actualizar...
¿Mejoraste rendimiento? → perf: Optimizar...
¿Refactorizaste código? → refactor: Simplificar/Refactorizar...
¿Agregaste/actualizaste pruebas? → test: Agregar...
¿Actualizaste dependencias? → chore: Actualizar...
¿Todo lo demás? → chore:
```

### Patrones Comunes en Empresas

```bash
# Nuevo endpoint de API
feat(api): Agregar endpoint GET /users/:id

# Corrección de bug de producción
fix(payment): Prevenir cargo duplicado en reintento

# Corrección de seguridad
fix(security): Sanitizar entrada de usuario en búsqueda

# Migración de base de datos
feat(db): Agregar índices para consultas de usuario

# Cambio de configuración
chore(config): Actualizar URL de base de datos de producción

# Actualización de dependencia
chore(deps): Actualizar lodash a 4.17.21

# Limpieza de código
refactor(auth): Eliminar funciones de validación no usadas

# Mejora de UI
feat(ui): Agregar spinner de carga al dashboard

# Adición de prueba
test(api): Agregar pruebas de integración para flujo de autenticación

# Actualización de CI/CD
ci: Agregar despliegue automatizado a staging
```

---

## Validación de Commits

Muchas empresas aplican estándares de mensajes de commit usando **validación de commits**. ¡Esto previene que commits no conformes entren a la base de código!

### ¿Qué es la Validación de Commits?

Validación automatizada de mensajes de commit contra reglas de commits convencionales. ¡Si tu mensaje de commit no sigue el formato, Git lo rechazará!

### Herramientas Comunes

#### commitlint (proyectos JavaScript/Node.js)

Herramienta más popular para proyectos JavaScript.

**Configuración** (usualmente hecha por tu líder de equipo):
```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

**Configuración** (`.commitlintrc.js`):
```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      ['feat', 'fix', 'docs', 'style', 'refactor', 'perf', 'test', 'chore', 'ci', 'build', 'revert']
    ],
    'subject-case': [2, 'never', ['upper-case']],
    'subject-max-length': [2, 'always', 50],
    'body-max-line-length': [2, 'always', 72]
  }
};
```

### ¿Qué Pasa Cuando Haces Commit?

#### ✅ Commit Válido (Pasa)
```bash
$ git commit -m "feat: Agregar autenticación de usuario"
✓ input: feat: Agregar autenticación de usuario
✓ subject may not be empty [subject-empty]
✓ type must be one of [type-enum]
✓ subject must not be sentence-case [subject-case]

[feature/auth abc123] feat: Agregar autenticación de usuario
```

#### ❌ Commit Inválido (Rechazado)
```bash
$ git commit -m "agregadas cosas"
✖ input: agregadas cosas
✖ type may not be empty [type-empty]
✖ subject may not be empty [subject-empty]

husky - commit-msg hook exited with code 1 (error)
```

### Errores Comunes de Validación y Correcciones

#### Error: "type may not be empty"
```bash
# ❌ Malo
git commit -m "actualizar modelo de usuario"

# ✅ Bueno
git commit -m "feat: Actualizar modelo de usuario"
```

#### Error: "subject may not be empty"
```bash
# ❌ Malo
git commit -m "feat:"

# ✅ Bueno
git commit -m "feat: Agregar validación de usuario"
```

#### Error: "type must be one of [allowed types]"
```bash
# ❌ Malo
git commit -m "agregado: nueva característica"

# ✅ Bueno
git commit -m "feat: Agregar nueva característica"
```

#### Error: "subject must not be sentence-case"
```bash
# ❌ Malo (capitalización de título)
git commit -m "feat: Agregar Autenticación De Usuario"

# ✅ Bueno (capitalizar solo la primera letra)
git commit -m "feat: Agregar autenticación de usuario"
```

#### Error: "subject is too long"
```bash
# ❌ Malo (más de 60 caracteres)
git commit -m "feat: Agregar una descripción realmente larga y detallada de autenticación de usuario"

# ✅ Bueno (usar cuerpo para detalles)
git commit -m "feat: Agregar autenticación de usuario

Implementar autenticación basada en JWT con tokens de refresco.
Agregar endpoints de login, logout y refresco de token."
```

---

## Operaciones Diarias con Git

### Comenzar tu Día

```bash
# 1. Verificar tu rama actual
git branch

# 2. Cambiar a develop
git checkout develop

# 3. Obtener últimos cambios
git pull origin develop

# 4. Crear tu rama de característica
git checkout -b feature/pagina-perfil-usuario

# ¡Ahora estás listo para codear!
```

### Durante el Desarrollo

```bash
# Verificar qué has cambiado
git status
git diff

# Preparar y confirmar frecuentemente (cada cambio lógico)
git add src/components/UserProfile.js
git commit -m "feat: Crear esqueleto de componente UserProfile"

# Continuar trabajando...
git add src/components/UserProfile.js
git add src/styles/profile.css
git commit -m "feat: Agregar estilos a componente UserProfile"
```

### Sincronizar con Cambios del Equipo

```bash
# Tu compañero fusionó algo a develop
# Quieres esos cambios en tu rama

git checkout develop
git pull origin develop
git checkout feature/pagina-perfil-usuario
git merge develop

# O usar rebase (historial más limpio)
git checkout feature/pagina-perfil-usuario
git rebase develop
```

---

## Escenarios del Mundo Real

### Escenario 1: Conflicto de Merge 😱

**Situación**: Estás intentando fusionar `develop` en tu rama, pero Git dice que hay un conflicto.

```bash
git merge develop
# Auto-merging src/api/users.js
# CONFLICT (content): Merge conflict in src/api/users.js
# Automatic merge failed; fix conflicts and then commit the result.
```

**Solución**:
```bash
# 1. Abrir el archivo en conflicto
# Verás marcadores así:

<<<<<<< HEAD (tus cambios)
function getUsers() {
  return api.fetch('/users');
}
=======
function getUsers() {
  return api.get('/api/v2/users');
}
>>>>>>> develop (sus cambios)

# 2. Editar el archivo para mantener lo que necesitas
function getUsers() {
  return api.get('/api/v2/users');
}

# 3. Marcar como resuelto
git add src/api/users.js
git commit -m "merge: Resolver conflicto en endpoint de API de usuarios"
```

**Consejo**: ¡Habla con el compañero que escribió el código en conflicto si no estás seguro de qué versión mantener!

---

## Mejores Prácticas de GitHub

### Pull Requests (PRs)

**Crear un Gran PR:**

**1. Escribir un Título Claro**
```
✅ Bueno:
- "feat: Agregar autenticación de usuario con OAuth2"
- "fix: Resolver pérdida de memoria en procesamiento de imágenes"
- "refactor: Optimizar consultas de base de datos para dashboard"

❌ Malo:
- "Actualizaciones"
- "Arreglar cosas"
- "PR para ticket-123"
```

**2. Escribir una Descripción Detallada**

```markdown
## Descripción
Implementa sistema de autenticación basado en JWT con tokens de refresco.

## Tipo de Cambio
- [x] Nueva característica
- [ ] Corrección de bug
- [ ] Cambio que rompe compatibilidad
- [ ] Actualización de documentación

## ¿Qué hace este PR?
- Agrega endpoints de login/logout
- Implementa generación y validación de token JWT
- Agrega mecanismo de token de refresco
- Actualiza modelo de usuario con campos de autenticación

## Cómo Probar
1. Iniciar el servidor: `npm run dev`
2. POST a `/api/auth/login` con credenciales
3. Verificar que se retorna token JWT
4. Usar token para acceder a endpoints protegidos
5. Probar flujo de refresco de token

## Checklist
- [x] Pruebas agregadas/actualizadas
- [x] Documentación actualizada
- [x] Sin cambios que rompen compatibilidad
- [x] El código sigue las guías de estilo
- [x] Auto-revisión del código completada
```

---

## Gestión de Releases y Versionado

### Versionado Semántico (SemVer)

La mayoría de proyectos siguen **Versionado Semántico**: `MAYOR.MENOR.PARCHE`

```
Versión: 2.3.5
         │ │ │
         │ │ └─ PARCHE: Correcciones de bugs (compatible hacia atrás)
         │ └─── MENOR: Nuevas características (compatible hacia atrás)
         └───── MAYOR: Cambios que rompen compatibilidad
```

**Ejemplos:**
```
1.0.0 → 1.0.1  (fix: corrección de bug)
1.0.1 → 1.1.0  (feat: nueva característica)
1.1.0 → 2.0.0  (feat!: cambio que rompe compatibilidad)
```

### release-it: Herramienta de Release Automatizada

**release-it** es una herramienta popular que automatiza todo el proceso de release.

#### Qué Hace release-it

1. ✅ Determina próxima versión basada en commits
2. ✅ Actualiza versión en `package.json`
3. ✅ Genera/actualiza `CHANGELOG.md`
4. ✅ Crea commit de Git para el release
5. ✅ Crea etiqueta de Git (ej: `v1.2.0`)
6. ✅ Empuja cambios y etiquetas al remoto
7. ✅ Crea release de GitHub con notas
8. ✅ Publica a npm (si está configurado)

#### Proceso de Release: Paso a Paso

**Ejecutar un Release:**

```bash
# release-it analiza commits y sugiere versión
npm run release
```

**Prompts interactivos:**
```
? Select increment (next version): (Use arrow keys)
  patch (1.2.3 → 1.2.4)
❯ minor (1.2.3 → 1.3.0)
  major (1.2.3 → 2.0.0)

? Commit (chore: release v1.3.0)? Yes
? Tag (v1.3.0)? Yes
? Push? Yes
? Create a release on GitHub (Release v1.3.0)? Yes
? Publish to npm? Yes
```

---

## Integración ClickUp-GitHub

### Descripción General

La integración de ClickUp con GitHub crea un flujo de trabajo fluido entre la gestión de tareas y el desarrollo de código. Esta integración vincula automáticamente commits, ramas y pull requests a tareas de ClickUp.

### Configuración de la Integración ClickUp-GitHub

**Paso 1: Habilitar Integración en ClickUp**
```
1. Ir a Configuración de ClickUp
2. Navegar a Integraciones
3. Buscar y hacer clic en GitHub
4. Hacer clic en "Agregar a ClickUp"
5. Autorizar acceso a GitHub
6. Seleccionar repositorios para conectar
```

**Paso 2: Vincular tu Primera Tarea**
```
1. Abrir una tarea de ClickUp
2. Copiar el ID de la tarea (ej., CU-abc123)
3. Usar este ID en tu flujo de trabajo Git
```

### Usando IDs de Tarea en tu Flujo de Trabajo

**Nomenclatura de Ramas con IDs de ClickUp:**
```bash
# Formato: tipo/CU-idtarea-descripción-breve
git checkout -b feature/CU-2x9h4z-autenticacion-usuario

# Ejemplos
git checkout -b bugfix/CU-3k8m2p-corregir-error-login
git checkout -b hotfix/CU-1a5c7d-parche-seguridad
```

**Mensajes de Commit con IDs de ClickUp:**
```bash
# Formato: tipo(scope): Acción (#CU-idtarea)
git commit -m "feat: Agregar login OAuth (#CU-2x9h4z)"
git commit -m "fix: Resolver error de validación (#CU-3k8m2p)"
git commit -m "docs: Actualizar documentación de API (#CU-4j9n1q)"

# Formato alternativo (ID de ClickUp al inicio)
git commit -m "CU-2x9h4z feat: Agregar funcionalidad de login OAuth"
```

**Pull Request con Integración ClickUp:**
```markdown
## Descripción
Implementa flujo de autenticación OAuth 2.0 para login de usuarios.

## Tarea ClickUp
- ID de Tarea: #CU-2x9h4z
- Enlace: https://app.clickup.com/t/2x9h4z

## Cambios
- Agregada configuración de proveedor OAuth
- Implementado manejador de callback de login
- Actualizada gestión de sesión de usuario

## Pruebas
- [ ] Probado con OAuth de Google
- [ ] Probado con OAuth de GitHub
- [ ] Verificada persistencia de sesión
```

### Características de Vinculación Automática

**Qué se Vincula Automáticamente:**

1. **Commits**
   - Cualquier commit con `#CU-idtarea` o `CU-idtarea` en el mensaje
   - Aparece en la actividad de la tarea de ClickUp
   - Muestra mensaje de commit y autor

2. **Ramas**
   - Ramas que contienen `CU-idtarea` en el nombre
   - Listadas en los adjuntos de la tarea
   - Muestra estado de la rama (activa/fusionada/eliminada)

3. **Pull Requests**
   - PRs con ID de tarea de ClickUp en título o descripción
   - Muestra estado del PR (abierto/fusionado/cerrado)
   - Muestra revisores y estado de aprobación

4. **Eventos de Merge**
   - Cuando el PR se fusiona, la tarea se actualiza automáticamente
   - Puede disparar cambios de estado (ej., "En Desarrollo" → "En Revisión")

### Comandos de ClickUp en GitHub

**Usando el Bot @clickup en Comentarios de PR:**
```markdown
# Vincular tareas adicionales
@clickup link CU-abc123

# Desvincular tareas
@clickup unlink CU-abc123

# Actualizar estado de tarea
@clickup status CU-abc123 "En Revisión"

# Agregar tiempo rastreado
@clickup time CU-abc123 2h 30m
```

### Ejemplos de Flujo de Trabajo

**Ejemplo 1: Desarrollo de Característica**
```bash
# 1. Tomar tarea de ClickUp
# Tarea: CU-5m2n8p "Implementar página de perfil de usuario"

# 2. Crear rama
git checkout develop
git pull origin develop
git checkout -b feature/CU-5m2n8p-pagina-perfil-usuario

# 3. Hacer cambios y commit
git add src/pages/Profile.tsx
git commit -m "feat: Agregar diseño de página de perfil (#CU-5m2n8p)"

git add src/components/ProfileCard.tsx
git commit -m "feat: Agregar componente de tarjeta de perfil (#CU-5m2n8p)"

git add tests/Profile.test.tsx
git commit -m "test: Agregar pruebas de página de perfil (#CU-5m2n8p)"

# 4. Push y crear PR
git push origin feature/CU-5m2n8p-pagina-perfil-usuario

# 5. Crear PR con referencia a tarea
gh pr create \
  --title "feat: Implementar página de perfil de usuario (#CU-5m2n8p)" \
  --body "Cierra #CU-5m2n8p
  
  ## Cambios
  - Creado diseño de página de perfil
  - Agregado componente de tarjeta de perfil
  - Implementada funcionalidad de edición
  
  ## Tarea ClickUp
  https://app.clickup.com/t/5m2n8p"

# Resultado: Todos los commits y PR se muestran automáticamente en la tarea de ClickUp
```

**Ejemplo 2: Corrección de Bug con Múltiples Tareas**
```bash
# Bug afecta múltiples características rastreadas en diferentes tareas
git checkout -b bugfix/CU-7k3p9m-corregir-errores-validacion

# Commits referencian tarea principal
git commit -m "fix: Resolver errores de validación de formulario (#CU-7k3p9m)"

# PR referencia todas las tareas relacionadas
gh pr create \
  --title "fix: Resolver errores de validación (#CU-7k3p9m)" \
  --body "Corrige problemas de validación que afectan múltiples formularios.

Tareas Relacionadas de ClickUp:
- #CU-7k3p9m (Principal)
- #CU-8n4q2l (Formulario de registro)
- #CU-9p5r3k (Formulario de perfil)

Las tres tareas se actualizarán cuando este PR se fusione."
```

**Ejemplo 3: Flujo de Trabajo de Sprint**
```bash
# Lunes: Planificación de sprint en ClickUp
# Tareas asignadas con prioridades

# Iniciar tarea de mayor prioridad
git checkout -b feature/CU-1a2b3c-integracion-pagos

# Trabajar en la tarea durante la semana
git commit -m "feat: Agregar integración de SDK de Stripe (#CU-1a2b3c)"
git commit -m "feat: Implementar formulario de pago (#CU-1a2b3c)"
git commit -m "test: Agregar pruebas de integración de pagos (#CU-1a2b3c)"

# La tarea de ClickUp rastrea automáticamente:
# - Todos los commits
# - Tiempo dedicado a la rama
# - Estado del PR
# - Comentarios de revisión

# Viernes: Revisar tareas completadas en ClickUp
# Todos los commits y PRs vinculados son visibles
```

### Automatización de Estado

**Configurar Cambios Automáticos de Estado:**

```yaml
# En Configuración de ClickUp > Integraciones > GitHub > Automatización

Disparadores:
  - Cuando se abre PR:
      Establecer estado: "En Revisión"
  
  - Cuando se aprueba PR:
      Establecer estado: "Aprobado"
  
  - Cuando se fusiona PR:
      Establecer estado: "Hecho"
  
  - Cuando se elimina rama:
      Establecer estado: "Desplegado"
```

**Actualizaciones Manuales de Estado desde Git:**
```bash
# Usar CLI o API de ClickUp
clickup task update CU-abc123 --status "En Progreso"

# O usar convenciones de mensaje de commit (si está configurado)
git commit -m "feat: Completar característica de login [status: Listo para Revisión] (#CU-abc123)"
```

### Mejores Prácticas para Integración ClickUp-GitHub

**1. Ubicación Consistente del ID de Tarea:**
```bash
# ✅ Bueno - Claro y al final
git commit -m "feat: Agregar autenticación de usuario (#CU-abc123)"
git commit -m "fix: Resolver fuga de memoria (#CU-def456)"

# ✅ También bueno - Al inicio
git commit -m "CU-abc123 feat: Agregar autenticación de usuario"

# ❌ Malo - Falta ID de tarea
git commit -m "feat: Agregar autenticación de usuario"

# ❌ Malo - Formato inconsistente
git commit -m "feat: Agregar auth CU-abc123"
```

**2. Una Tarea Principal por Rama:**
```bash
# ✅ Bueno - Rama enfocada
feature/CU-abc123-autenticacion-usuario

# ❌ Malo - Múltiples tareas no relacionadas
feature/CU-abc123-CU-def456-multiples-caracteristicas
```

**3. Vincular Tareas Relacionadas en Descripción de PR:**
```markdown
## Tarea Principal
#CU-abc123

## Tareas Relacionadas
- #CU-def456 (Dependencia)
- #CU-ghi789 (Trabajo de seguimiento)
```

**4. Usar Campos de ClickUp en Commits:**
```bash
# Rastrear tiempo
git commit -m "feat: Agregar pasarela de pagos (#CU-abc123) [time: 3h]"

# Agregar etiquetas
git commit -m "fix: Parche de seguridad (#CU-abc123) [label: security]"
```

### Solución de Problemas de Integración

**Problema: La Tarea No se Vincula Automáticamente**
```bash
# Verificación 1: Verificar formato del ID de tarea
# Formatos correctos:
#CU-abc123
CU-abc123
(#CU-abc123)

# Verificación 2: Asegurar que el repositorio esté conectado en ClickUp
# Configuración > Integraciones > GitHub > Gestionar Repositorios

# Verificación 3: Verificar que el commit esté empujado
git log --oneline  # Ver commit localmente
git push origin feature-branch

# Verificación 4: Esperar unos minutos
# La integración puede tardar 1-5 minutos en sincronizar
```

**Problema: El PR No Aparece en ClickUp**
```markdown
# Solución: Mencionar ID de tarea en título o descripción del PR
Título: "feat: Autenticación de usuario (#CU-abc123)"

O en descripción:
Implements #CU-abc123
Fixes #CU-abc123
Closes #CU-abc123
```

**Problema: Estado Incorrecto de Tarea Después de Merge**
```
# Solución: Actualizar reglas de automatización en ClickUp
Configuración > Integraciones > GitHub > Editar Automatización
Verificar que los mapeos de estado sean correctos
```

### Características Avanzadas de Integración

**Comandos Slash de ClickUp en Comentarios de PR:**
```markdown
# Actualizar prioridad de tarea
/clickup priority CU-abc123 urgent

# Asignar tarea
/clickup assign CU-abc123 @usuario

# Agregar elemento de checklist
/clickup checklist CU-abc123 "Desplegar a staging"

# Agregar comentario a tarea
/clickup comment CU-abc123 "PR está listo para revisión"
```

**Integración con GitHub Actions:**
```yaml
# .github/workflows/clickup-sync.yml
name: ClickUp Sync

on:
  pull_request:
    types: [opened, closed]

jobs:
  update-clickup:
    runs-on: ubuntu-latest
    steps:
      - name: Actualizar Tarea ClickUp
        uses: clickup/github-action@v1
        with:
          api-token: ${{ secrets.CLICKUP_API_TOKEN }}
          task-id: ${{ github.event.pull_request.head.ref }}
          status: ${{ github.event.action == 'closed' && 'Hecho' || 'En Revisión' }}
```

**Webhooks Personalizados:**
```javascript
// Listener de webhook para automatización personalizada
const express = require('express');
const app = express();

app.post('/clickup-webhook', (req, res) => {
  const { event, task_id, history_items } = req.body;
  
  if (event === 'taskStatusUpdated') {
    // Disparar workflow de GitHub Actions
    // O actualizar etiquetas de issue de GitHub
    // O enviar notificación a Slack
  }
  
  res.sendStatus(200);
});
```

### Referencia Rápida: Comandos ClickUp-Git

```bash
# Crear rama con tarea
git checkout -b feature/CU-{idtarea}-{descripción}

# Commit con tarea
git commit -m "{tipo}: {mensaje} (#CU-{idtarea})"

# Formato de título de PR
"feat: Nombre de característica (#CU-{idtarea})"

# Vincular múltiples tareas en PR
"Closes #CU-tarea1, #CU-tarea2"

# Verificar estado de integración
# Visitar: https://app.clickup.com/settings/integrations/github
```

---

## Mejores Prácticas

### ✅ HACER

1. **Hacer commit frecuentemente, push regularmente**
   ```bash
   # Commits pequeños y enfocados son mejores que enormes
   git commit -m "feat: Agregar modelo de usuario"
   git commit -m "feat: Agregar validación de usuario"
   git commit -m "test: Agregar pruebas de modelo de usuario"
   ```

2. **Pull antes de push**
   ```bash
   git pull origin develop  # Siempre sincronizar primero
   git push origin feature/tu-rama
   ```

3. **Usar nombres descriptivos de rama**
   - ✅ `feature/autenticacion-usuario`
   - ✅ `bugfix/error-redireccion-login`
   - ❌ `fix`
   - ❌ `temp`
   - ❌ `rama-juan`

4. **Escribir mensajes de commit significativos** (usar Commits Convencionales)
   ```bash
   # Bueno
   git commit -m "feat: Implementar autenticación JWT"
   git commit -m "fix: Resolver condición de carrera en procesamiento de órdenes"
   git commit -m "refactor(api): Simplificar manejo de errores"
   
   # Malo
   git commit -m "cambios"
   git commit -m "wip"
   git commit -m "Arregladas cosas"  # Capitalización incorrecta, sin tipo apropiado
   ```

### ❌ NO HACER

1. **No hacer commit directamente a main/develop**
   - Siempre usar ramas de características
   - Estas ramas usualmente están protegidas de todos modos

2. **No hacer commit de información sensible**
   ```bash
   # Nunca hacer commit de:
   # - Claves de API
   # - Contraseñas
   # - Credenciales de base de datos
   # - Archivos .env con secretos
   
   # ¡Usar .gitignore!
   ```

---

## Referencia Rápida

### Comandos Esenciales

```bash
# Estado e Información
git status                          # Verificar estado actual
git log --oneline                   # Ver historial de commits
git branch                          # Listar ramas
git diff                            # Ver cambios no preparados

# Flujo de Trabajo Básico
git checkout -b feature/nombre      # Crear y cambiar a rama
git add .                           # Preparar todos los cambios
git commit -m "mensaje"             # Confirmar cambios
git push origin nombre-rama         # Empujar al remoto

# Sincronización
git fetch origin                    # Descargar cambios remotos
git pull origin nombre-rama         # Fetch + merge
git merge nombre-rama               # Fusionar rama en actual

# Gestión de Ramas
git checkout nombre-rama            # Cambiar rama
git branch -d nombre-rama           # Eliminar rama local
git branch -a                       # Listar todas las ramas

# Deshacer Cosas
git checkout -- archivo.js          # Descartar cambios de archivo
git reset HEAD~1                    # Deshacer último commit (mantener cambios)
git reset --hard HEAD~1             # Deshacer último commit (perder cambios)
git revert hash-commit              # Crear nuevo commit que deshace cambios

# Guardar Temporalmente
git stash                           # Guardar trabajo temporalmente
git stash pop                       # Restaurar trabajo guardado
git stash list                      # Ver todos los stashes
```

---

## Obtener Ayuda

### Cuando Estés Atascado
1. **Verificar estado**: `git status` te dice en qué estado estás
2. **Leer el mensaje de error**: Git usualmente te dice qué hacer
3. **Buscar en Google el error**: Hay muchas probabilidades de que alguien más tuvo el mismo problema
4. **Preguntar a un desarrollador senior**: ¡No luches durante horas!

### Recursos Útiles
- [Documentación Oficial de Git](https://git-scm.com/doc)
- [Oh Shit, Git!?!](https://ohshitgit.com/) - Corregir errores comunes
- [Learn Git Branching](https://learngitbranching.js.org/) - Tutorial interactivo
- [Guía Avanzada de Git para Seniors](./git-guia-avanzada-seniors-es.md) - Para cuando estés listo para subir de nivel

### Comunicación con el Equipo
- Antes de hacer force-push a ramas compartidas, pregunta a tu equipo
- Cuando tengas dudas sobre resolución de conflictos, consulta al autor original
- Usa comentarios de PR para discutir el enfoque
- No tengas miedo de hacer preguntas "tontas" - ¡todos fueron principiantes alguna vez!

---

## Referencia Rápida de SOP para Juniors

### Rutina Diaria de Git
```bash
# Mañana
git checkout develop
git pull origin develop
git checkout -b feature/mi-tarea

# Durante el día
git add .
git commit -m "feat: Agregar descripción de característica"
git push origin feature/mi-tarea

# Antes de irte
git status  # Asegurarse de que todo esté confirmado
```

### Antes de Crear un PR
```
☐ Todos los commits siguen formato de commits convencionales
☐ Las pruebas pasan localmente
☐ Código linteado y formateado
☐ Sin console.logs o código de debug
☐ La rama está actualizada con develop
☐ La descripción del PR está completa
☐ Vinculado a issue/ticket relevante
```

### Al Revisar un PR
```
☐ Leer la descripción y el issue vinculado
☐ Entender qué problema se está resolviendo
☐ Verificar el código por problemas obvios
☐ Probar localmente si es posible
☐ Proporcionar retroalimentación constructiva
☐ Aprobar si todo se ve bien
```

### Cuando Te Atasques
```
1. Intentar `git status` - te dice el estado actual
2. Leer el mensaje de error completamente
3. Intentar `git log --oneline -10` - ver historial reciente
4. Verificar esta guía para el escenario
5. Preguntar a un desarrollador senior (¡no luches solo!)
```

### Comandos Git que Usarás Diariamente
```bash
git status                        # Verificar estado actual
git add .                         # Preparar todos los cambios
git commit -m "tipo: Mensaje"     # Confirmar cambios
git push origin nombre-rama       # Empujar al remoto
git pull origin develop           # Obtener últimos cambios
git checkout -b feature/nombre    # Crear nueva rama
git checkout nombre-rama          # Cambiar ramas
git log --oneline -10            # Ver commits recientes
```

### Comandos de Emergencia
```bash
# Deshacer último commit (mantener cambios)
git reset HEAD~1

# Descartar todos los cambios locales
git checkout .

# Abortar un merge
git merge --abort

# Guardar trabajo temporalmente
git stash
git stash pop  # Restaurar después
```

### Buenos Hábitos para Construir
```
✅ Hacer commit frecuentemente (pequeños, trozos lógicos)
✅ Pull antes de empezar a trabajar cada día
✅ Escribir mensajes de commit claros
✅ Mantener PRs pequeños y enfocados
✅ Responder a retroalimentación de PR prontamente
✅ Probar tu código antes de empujar
✅ Hacer preguntas cuando no estés seguro
✅ Mantener ramas de corta duración (< 1 semana)
```

### Señales de Alerta para Evitar
```
❌ Hacer commit directamente a main/develop
❌ Hacer force push a ramas compartidas
❌ Hacer commit de secretos o claves de API
❌ Escribir mensajes de commit vagos
❌ Crear PRs masivos (más de 500 líneas)
❌ Dejar PRs sin terminar durante semanas
❌ Ignorar fallas de CI
❌ No probar antes de empujar
```

### Obtener Ayuda
```
1. Esta guía (¡márala como favorita!)
2. Documentación de Git del equipo
3. Tu mentor/compañero asignado
4. Canal de Slack/Teams del equipo
5. Desarrolladores senior
6. Stack Overflow (para preguntas generales de Git)
```

---

## Consejos Finales

1. **Practicar en un repositorio de prueba** - Crea un repo personal para experimentar
2. **Leer comentarios de PR cuidadosamente** - Las revisiones de código son oportunidades de aprendizaje
3. **Usar una GUI de Git si ayuda** - Herramientas como GitKraken, SourceTree, o la integración Git de VS Code pueden visualizar ramas
4. **Los mensajes de commit importan** - Tu yo futuro (y compañeros) te lo agradecerán
5. **Cuando tengas dudas, pregunta** - ¡Romper el repo es más difícil de lo que piensas, pero pregunta antes de hacer algo aterrador!

---

## Recuerda

- **Git es tu red de seguridad** - Casi todo puede deshacerse
- **Los commits son baratos** - Hazlos frecuentemente
- **Las ramas son baratas** - Créalas liberalmente
- **La comunicación es clave** - Habla con tu equipo
- **Todos cometen errores** - Aprende de ellos

¡Feliz codificación! 🚀

---

*¿Preguntas? ¿Encontraste un error? ¡Abre un PR o pregunta a tu líder de equipo!*
