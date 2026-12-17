# Qué es DueloDev

Plataforma de concurso de programación para un evento escolar de 15–20 personas
o más. El organizador administra salas de dos o tres jugadores. Los participantes
resuelven retos y reciben veredictos del juez automático, con estado y puntuación
en tiempo real. El organizador decide manualmente los avances del torneo.

## Bloques implementados

- `web/`: Next.js/React, portada, acceso de jugadores, panel admin, sala, editor,
  ranking, avisos de salida/reconexión y visualización autorizada de rivales.
- `api/`: sesiones, permisos, salas, problemas, envíos, ranking, administración,
  migraciones, auditoría, retención y persistencia PostgreSQL.
- `realtime/`: WebSocket, sincronización, presencia, modos de juego, Yjs,
  consentimiento de código y distribución de resultados.
- `packages/shared/`: contratos, validaciones, eventos y reglas compartidas.
- `judge/`: compilación/ejecución, límites, evaluación y worker durable.
- `problems/`: catálogo, manifests, casos y soluciones de referencia.
- `scripts/`: arranque/parada/diagnóstico del torneo, VM y smokes.
- `.github/workflows/ci.yml`: lint/formato, tipos, unitarias, integración,
  auditoría de dependencias y verificaciones del juez.

Hay modos Puntos y Rondas, dificultades Inicial/Fácil/Medio y soporte en código
para Python/C++/Java. Verificar los tres runtimes al reconstruir. Los resultados
se conservan; la selección administrativa no requiere bracket automático.

## Arquitectura

Navegador -> API y Realtime -> PostgreSQL/Redis. API encola en Redis Streams;
worker en VM aislada consume, ejecuta en Docker rootless y publica el resultado.
Realtime entrega veredicto y ranking a los jugadores. Nunca ejecutar soluciones
no confiables en el host de desarrollo o servidor web.

## Continuidad

No subir secretos, discos virtuales, bases locales, capturas o scripts temporales.
Usar cambios pequeños con pruebas relevantes y commits explícitos. Las nuevas
instrucciones del propietario prevalecen sobre bitácoras antiguas. Revisar el rol
y correo admin desde los contratos actuales sin publicar credenciales.
