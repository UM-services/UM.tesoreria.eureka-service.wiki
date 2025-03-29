# Issues Activos - Servidor Eureka

## #32: Actualización de Versiones y Configuración Inicial
**Creado:** 2025-03-29T10:42:46+00:00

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

