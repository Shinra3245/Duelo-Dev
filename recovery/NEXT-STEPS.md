# Estado y ruta de continuación

Fecha: 2026-12-17. Código base previo a esta conservación: `0cbd29b`.

## Evidencia disponible

- Typecheck y lint pasaron en la última revisión.
- Git contiene pruebas unitarias, integración PostgreSQL/Redis y Playwright.
- Hay smokes de VM, aislamiento, worker y catálogo multilenguaje.
- La suite completa actual no tiene resultado final confirmado: ejecución
  restringida falló por EPERM y la repetición fue interrumpida.
- El audit actual no terminó por DNS. Cero vulnerabilidades en bitácoras previas
  no garantiza cero vulnerabilidades hoy.
- No se confirmó ningún despliegue público vigente.

## Orden de trabajo

1. Reconstruir VM según PROJECT-RECOVERY.md, resolver módulo VirtualBox y verificar
   rootless, cgroups y límites. No usar código de jugadores hasta aprobar aislamiento.
2. Configurar secretos nuevos, arrancar PostgreSQL/Redis y aplicar migraciones
   mediante los scripts existentes. Restaurar datos sólo desde respaldo verificado.
3. Ejecutar npm ci, typecheck, lint, pruebas, build y auditoría. Revisar formato
   sobre archivos versionados; no incorporar parches locales por accidente.
4. Ejecutar integración en servicios desechables y E2E en perfiles independientes:
   admin, sala de 2/3, acceso, inicio, problema, código rival con consentimiento,
   envíos AC/WA para Python/C++/Java, reconexión y ranking.
5. Medir latencia y carga real del juez. Los benchmarks históricos incumplían las
   metas; hubo optimizaciones posteriores pero se necesita medición nueva.
6. Calibrar dificultad con participantes, revisar identidad sin contraseña y
   duración de Rondas con el propietario antes de congelar reglas del torneo.
7. Preparar guía de producción para duelodev.site: arquitectura por componente,
   comparación gratuita/de pago con precios oficiales fechados, presupuesto MXN,
   DNS/TLS, backups, restauración, monitoreo, staging y rollback. Confirmar dominio
   y precios de nuevo; no asumir disponibilidad histórica.
8. Hacer ensayo con 15–20 jugadores y congelar versión sólo con evidencia real.

Power-ups necesitan especificación y validación de efectos autoritativos antes de
implementarlos. Bracket automático y más lenguajes quedan como mejoras posteriores.

## Al terminar un bloque

Registrar fecha, commit, comportamiento, pruebas realmente ejecutadas, limitaciones
y siguiente paso en esta carpeta. Evitar porcentajes sin criterios de aceptación.
No publicar secretos, cookies, fuentes privadas de participantes ni datos personales.
