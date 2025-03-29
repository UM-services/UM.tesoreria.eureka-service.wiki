# Issues Cerrados - Servidor Eureka

## #34: chore(deps): actualizar versiones y configuración inicial
**Creado:** 2025-03-29T10:52:22+00:00
**Cerrado:** 2025-03-29T10:52:31+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

- Actualizar Spring Boot a 3.4.4
- Actualizar Spring Cloud a 2024.0.1
- Actualizar documentación y scripts

Closes #32

---

## #33: chore(deps): actualizar versiones y configuración inicial
**Creado:** 2025-03-29T10:45:18+00:00
**Cerrado:** 2025-03-29T10:45:56+00:00

**Labels:** documentation, enhancement

- Actualizar Java de 21 a 24
- Actualizar Spring Boot a 3.4.4
- Actualizar Spring Cloud a 2024.0.1
- Actualizar imágenes Docker a eclipse-temurin:24
- Actualizar documentación y scripts

Closes #32

---

## #32: Actualización de Versiones y Configuración Inicial
**Creado:** 2025-03-29T10:42:46+00:00
**Cerrado:** 2025-03-29T10:45:57+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

# Actualización de Versiones y Configuración Inicial

## Descripción
Se han realizado actualizaciones importantes en las versiones de las dependencias y configuración inicial del proyecto.

## Cambios Realizados
- Actualización de Java de 21 a 24
- Actualización de Spring Boot de 3.4.3 a 3.4.4
- Actualización de Spring Cloud de 2024.0.0 a 2024.0.1
- Actualización de imágenes Docker:
  - Base: eclipse-temurin:21-jre-alpine → eclipse-temurin:24-jre-alpine
  - Build: maven:3-eclipse-temurin-21-alpine → maven:3-eclipse-temurin-24-alpine

## Impacto
- Mejora en el rendimiento y seguridad con las nuevas versiones
- Actualización de la documentación y configuración
- Ajustes en los scripts de generación de documentación

## Estado
- [x] Actualización de dependencias
- [x] Actualización de imágenes Docker
- [x] Actualización de documentación
- [x] Verificación de compatibilidad

## Referencias
- [CHANGELOG.md](CHANGELOG.md)
- [pom.xml](pom.xml)
- [Dockerfile](Dockerfile)
- [Dockerfile.local](Dockerfile.local)

## Labels
- enhancement
- dependencies
- documentation

---

## #31: chore(deps): bump spring-boot-starter-parent to 3.4.3
**Creado:** 2025-02-21T21:50:01+00:00
**Cerrado:** 2025-02-21T21:50:28+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

* Core updates:
- update spring-boot-starter-parent from 3.4.2 to 3.4.3
- verify spring cloud compatibility
- update transitive dependencies

* Dependency verification:
- spring-boot-actuator
- spring-cloud-netflix
- spring-boot-test
- caffeine cache
- logging dependencies

* Testing:
- run complete test suite
- verify actuator endpoints
- check service registration
- validate metrics and monitoring
- confirm health checks
- review logs and traces

* Documentation:
- update version references
- document breaking changes
- add rollback instructions
- verify configuration examples

Security: This update includes important security fixes from Spring Boot 3.4.3

Closes #30

---

## #30: Actualizar Spring Boot a versión 3.4.3 y dependencias relacionadas
**Creado:** 2025-02-21T21:43:53+00:00
**Cerrado:** 2025-02-21T21:50:29+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation

## Título
Actualizar Spring Boot a versión 3.4.3 y dependencias relacionadas

## Descripción
Se requiere actualizar Spring Boot de la versión 3.4.2 a 3.4.3 para aprovechar las últimas mejoras de seguridad y rendimiento.

### Cambios Necesarios

#### Core Updates
- [ ] Actualizar `spring-boot-starter-parent` a 3.4.3
- [ ] Verificar compatibilidad con Spring Cloud
- [ ] Actualizar dependencias transitivas

#### Dependencias a Revisar
1. Spring Boot Actuator
2. Spring Cloud Netflix
3. Spring Boot Test
4. Caffeine Cache
5. Dependencias de logging

### Verificaciones

#### Tests
- [ ] Ejecutar suite completa de tests
- [ ] Verificar endpoints de Actuator
- [ ] Comprobar registro de servicios
- [ ] Validar métricas y monitoreo

#### Funcionalidad
- [ ] Verificar registro de servicios
- [ ] Comprobar descubrimiento
- [ ] Validar health checks
- [ ] Revisar logs y trazas

### Consideraciones
- Backup de configuración actual
- Documentar cambios en breaking changes
- Plan de rollback si necesario
- Actualizar documentación

## Labels
- dependencies
- security
- enhancement
- spring-boot

## Prioridad
Alta - Actualización de seguridad

## Estimación
1 story point

---

## #29: fix(wiki): improve error handling and wiki content formatting
**Creado:** 2025-02-15T00:36:35+00:00
**Cerrado:** 2025-02-15T00:36:48+00:00

**Milestone:** Documentación

**Labels:** documentation

* Error handling improvements:
- standardize milestone and label data handling
- add structured logging
- improve error messages for Eureka service
- implement retry logic for Git operations
- enhance JSON validation

* Wiki structure enhancements:
- add Architecture and Configuration sections
- improve navigation between pages
- update internal wiki links
- standardize page templates

* Code quality:
- fix service name references (Eureka not Facturador)
- add debug logging
- improve error traceability
- enhance resource cleanup
- add type hints

* Testing:
- add validation for empty milestones
- handle various label formats
- verify wiki link generation
- ensure proper resource cleanup

BREAKING CHANGE: Wiki content structure has been reorganized. All custom wiki pages may need to be updated.

Closes #28

---

## #28: Mejorar manejo de errores y formato en generación de wiki
**Creado:** 2025-02-15T00:34:09+00:00
**Cerrado:** 2025-02-15T00:36:50+00:00

**Milestone:** Documentación

**Labels:** documentation

## Título
Mejorar manejo de errores y formato en generación de wiki

## Descripción
Se necesita mejorar el manejo de errores y el formato del contenido en el script de generación de wiki (`generate_wiki.py`).

### Problemas Actuales
1. Manejo inconsistente de tipos de datos en milestones y labels
2. Mensajes de error específicos para el servicio Facturador
3. Falta de validación en algunos casos de borde
4. Estructura de navegación wiki incompleta

### Cambios Propuestos

#### Manejo de Datos
- [ ] Estandarizar el manejo de milestones (diccionario vs string)
- [ ] Mejorar la función `format_labels` para todos los casos posibles
- [ ] Validar contenido JSON antes de procesar
- [ ] Agregar logging estructurado

#### Estructura Wiki
- [ ] Agregar sección de Arquitectura
- [ ] Incluir sección de Configuración
- [ ] Mejorar navegación entre páginas
- [ ] Actualizar enlaces internos

#### Mensajes de Error
- [ ] Corregir referencias al servicio (Eureka, no Facturador)
- [ ] Mejorar mensajes de error para debugging
- [ ] Agregar trazabilidad en operaciones críticas
- [ ] Implementar retry en operaciones Git

### Testing
- [ ] Verificar manejo de milestones vacíos
- [ ] Probar diferentes formatos de labels
- [ ] Validar generación de enlaces wiki
- [ ] Comprobar limpieza de recursos

## Labels
- bug
- enhancement
- documentation
- wiki

## Impacto
Medio - Mejora la robustez y mantenibilidad del sistema de documentación

## Estimación
2 story points

---

## #27: feat(docs): implement automated documentation and wiki generation
**Creado:** 2025-02-14T23:45:52+00:00
**Cerrado:** 2025-02-14T23:46:14+00:00

**Milestone:** Documentación

**Labels:** documentation

* GitHub Pages setup:
- add Jekyll configuration with Cayman theme
- configure navigation and metadata
- create initial documentation structure
- enhance README with project details

* Documentation automation:
- create pages.yml workflow for GitHub Actions
- implement daily and event-driven updates
- configure required permissions
- setup deployment environment

* Python scripts:
- add fetch_github_data.py for issues/milestones
- add generate_docs.py with Jinja2 templates
- add generate_wiki.py with Git integration
- implement error handling and logging

* Security improvements:
- implement secure token handling
- configure minimal required permissions
- add error validation and recovery
- enhance cleanup procedures

BREAKING CHANGE: Documentation structure now requires Python 3.11 and additional dependencies for generation scripts.

Closes #26

---

## #26: Implementar generación automática de documentación y wiki
**Creado:** 2025-02-14T23:43:55+00:00
**Cerrado:** 2025-02-21T21:43:08+00:00

**Milestone:** Documentación

**Labels:** documentation

## Título
Implementar generación automática de documentación y wiki

## Descripción
Se requiere implementar un sistema automatizado para generar y mantener actualizada la documentación del proyecto, incluyendo GitHub Pages y Wiki.

### Objetivos
1. Configurar GitHub Pages con Jekyll
2. Implementar generación automática de documentación
3. Mantener Wiki sincronizada con el proyecto
4. Documentar arquitectura y componentes principales

### Implementación

#### GitHub Actions Workflow
- Crear workflow `pages.yml` para:
  - Ejecutar diariamente
  - Activarse con push a main
  - Responder a cambios en issues/milestones
  - Gestionar permisos necesarios

#### Estructura de Documentación
- Configurar Jekyll con tema Cayman
- Organizar documentación en secciones:
  - Documentación técnica
  - Guía de configuración
  - Documentación de API
  - Guía de desarrollo

#### Scripts Python
1. `fetch_github_data.py`:
   - Obtener issues y milestones
   - Almacenar datos en formato JSON

2. `generate_docs.py`:
   - Generar páginas de documentación
   - Usar templates Jinja2
   - Mantener formato consistente

3. `generate_wiki.py`:
   - Sincronizar Wiki de GitHub
   - Manejar autenticación y permisos
   - Gestionar contenido dinámico

### Testing
- [ ] Verificar generación correcta de páginas
- [ ] Comprobar actualización automática
- [ ] Validar permisos y tokens
- [ ] Revisar formato y estilos
- [ ] Probar integración con Wiki

### Seguridad
- Gestión segura de tokens
- Permisos mínimos necesarios
- Manejo de errores y logging

## Labels
- documentation
- automation
- enhancement
- github-pages
- wiki

---

## #25: build(deps): optimize logging and cache dependencies
**Creado:** 2025-02-09T14:25:01+00:00
**Cerrado:** 2025-02-09T14:25:17+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

* Logging improvements:
- exclude spring-boot-starter-logging from eureka server
- add explicit spring-boot-starter-logging dependency
- remove explicit commons-logging from dependencyManagement
- maintain commons-logging exclusions in relevant starters

* Cache support:
- add spring-boot-starter-cache dependency
- ensure caffeine cache implementation

* Dependency cleanup:
- standardize on Logback as logging implementation
- remove duplicate logging implementations
- optimize dependency tree

BREAKING CHANGE: Logging implementation now standardized on Logback. All custom logging configurations may need to be updated.

Closes #24

---

## #24: Optimizar gestión de logging y caché en Eureka Service
**Creado:** 2025-02-09T14:21:44+00:00
**Cerrado:** 2025-02-09T14:25:18+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

## Título
Optimizar gestión de logging y caché en Eureka Service

## Descripción
Se requiere mejorar la gestión de logging y caché en el servicio Eureka, eliminando dependencias duplicadas y estandarizando el uso de Logback como implementación de logging.

### Cambios en Dependencias

#### Logging
- Excluir `spring-boot-starter-logging` de `spring-cloud-starter-netflix-eureka-server`
- Añadir explícitamente `spring-boot-starter-logging` para asegurar el uso de Logback
- Eliminar la dependencia explícita de commons-logging del dependencyManagement
- Mantener exclusiones de commons-logging en todos los starters relevantes

#### Caché
- Añadir `spring-boot-starter-cache` para soporte de caché
- Mantener `caffeine` como implementación de caché

### Objetivos
1. Evitar conflictos de implementaciones de logging
2. Estandarizar el uso de Logback como framework de logging
3. Mejorar el soporte de caché en la aplicación
4. Reducir el tamaño del artefacto final eliminando dependencias duplicadas

## Testing
Por favor verificar:
- [ ] La aplicación inicia correctamente
- [ ] Los logs se generan apropiadamente usando Logback
- [ ] No hay warnings de dependencias duplicadas al construir
- [ ] La caché funciona según lo esperado

## Impacto
Este cambio afecta a la configuración base del proyecto. No debería tener impacto en la funcionalidad, pero mejora la gestión de dependencias.

## Labels
- dependencies
- optimization
- logging
- cache

---

## #23: fix(deps): update Spring Boot and add dependency configurations
**Creado:** 2025-01-31T20:15:36+00:00
**Cerrado:** 2025-01-31T20:15:57+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

- Update Spring Boot starter parent to 3.4.2
- Add hibernate-validator for validation support
- Add caffeine for caching capabilities
- Add spring-boot-starter-web
- Configure commons-logging exclusions to prevent conflicts

Closes #22

---

## #22: Update Spring Boot version and add dependency configurations
**Creado:** 2025-01-31T20:12:59+00:00
**Cerrado:** 2025-01-31T20:13:09+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

## Description
This PR includes the following changes to the `pom.xml`:

### Version Updates
- Updated Spring Boot starter parent version from 3.4.1 to 3.4.2

### Added Dependencies
- Added hibernate-validator
- Added caffeine cache library
- Added spring-boot-starter-web

### Configuration Changes
- Added commons-logging exclusions to multiple dependencies to avoid conflicts
- Added global commons-logging dependency management with provided scope
- Added exclusions for commons-logging in:
  - spring-boot-starter-actuator
  - spring-cloud-starter-netflix-eureka-server
  - spring-cloud-starter-bootstrap
  - spring-boot-starter-web

### Technical Details
The changes aim to:
- Keep the project up to date with the latest Spring Boot version
- Provide validation capabilities through hibernate-validator
- Add caching support with caffeine
- Properly manage commons-logging dependencies to avoid conflicts

### Testing
Please verify:
- [ ] Application builds successfully
- [ ] All dependencies resolve correctly
- [ ] No commons-logging conflicts in the classpath
- [ ] Basic functionality works as expected

## Labels
- dependencies
- enhancement

---

## #21: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-29T20:51:43+00:00
**Cerrado:** 2024-12-29T20:53:01+00:00

Sin descripción

---

## #20:  Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-29T20:49:02+00:00
**Cerrado:** 2024-12-29T20:53:02+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #19: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T08:02:18+00:00
**Cerrado:** 2024-12-06T08:02:38+00:00

…doc 2.7.0

---

## #18: Upgrading versions
**Creado:** 2024-10-29T09:27:58+00:00
**Cerrado:** 2024-10-29T09:28:06+00:00

Sin descripción

---

## #17: Upgrading versions
**Creado:** 2024-10-02T09:18:32+00:00
**Cerrado:** 2024-10-02T09:18:45+00:00

Sin descripción

---

## #16: Actuator Added
**Creado:** 2024-09-11T22:08:45+00:00
**Cerrado:** 2024-09-11T22:08:53+00:00

Sin descripción

---

## #15: Configuration changed
**Creado:** 2024-09-11T18:39:09+00:00
**Cerrado:** 2024-09-11T18:39:17+00:00

Sin descripción

---

## #14: Update README.md
**Creado:** 2024-09-09T08:59:18+00:00
**Cerrado:** 2024-09-09T08:59:26+00:00

Sin descripción

---

## #13: Pipeline improved
**Creado:** 2024-07-27T15:53:34+00:00
**Cerrado:** 2024-07-27T15:53:41+00:00

Sin descripción

---

## #12: Upgrading versiones and moving to eureka
**Creado:** 2024-07-22T00:06:02+00:00
**Cerrado:** 2024-07-22T00:06:08+00:00

Sin descripción

---

## #11: Deleting config server
**Creado:** 2024-07-13T13:56:56+00:00
**Cerrado:** 2024-07-13T13:57:03+00:00

Sin descripción

---

## #10: Upgrade versions
**Creado:** 2024-07-06T00:04:59+00:00
**Cerrado:** 2024-07-06T00:05:05+00:00

Sin descripción

---

## #9: Spring Boot upgraded
**Creado:** 2024-05-28T07:27:02+00:00
**Cerrado:** 2024-05-28T07:27:10+00:00

Sin descripción

---

## #8: POM description changed
**Creado:** 2024-04-14T14:46:27+00:00
**Cerrado:** 2024-04-14T14:46:33+00:00

Sin descripción

---

## #7: Updating bootstrap.yml
**Creado:** 2024-03-25T18:39:20+00:00
**Cerrado:** 2024-03-25T18:39:26+00:00

Sin descripción

---

## #6: upgrade version and change bootstrap.yml
**Creado:** 2024-03-23T09:23:36+00:00
**Cerrado:** 2024-03-23T09:23:44+00:00

Sin descripción

---

## #5: Dockerizing ...
**Creado:** 2024-03-02T23:10:29+00:00
**Cerrado:** 2024-03-02T23:10:35+00:00

Sin descripción

---

## #4: Dockerizing ...
**Creado:** 2024-03-01T10:42:28+00:00
**Cerrado:** 2024-03-01T10:42:33+00:00

Sin descripción

---

## #3: Banner changed
**Creado:** 2024-02-29T09:59:18+00:00
**Cerrado:** 2024-02-29T09:59:24+00:00

Sin descripción

---

## #2: Dockerfile added
**Creado:** 2024-02-27T18:29:49+00:00
**Cerrado:** 2024-02-27T18:29:55+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2024-02-27T18:22:33+00:00
**Cerrado:** 2024-02-27T18:22:39+00:00

Sin descripción

---

