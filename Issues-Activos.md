# Issues Activos - Servidor Eureka

## #30: Actualizar Spring Boot a versión 3.4.3 y dependencias relacionadas
**Creado:** 2025-02-21T21:43:53+00:00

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

