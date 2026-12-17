# DueloDev: estado y recuperación

Punto de conservación: 17 de diciembre de 2026. Base de código revisada:
`0cbd29b`, rama `feat/semana-0-cimientos`. Este documento se versiona por petición
expresa del propietario; las bitácoras de agentes y los secretos siguen siendo locales.

## Implementado

Monorepo Node >=24 con API TypeScript, Realtime WebSocket/Yjs, Next.js 16.3.8,
React 19, contratos shared y juez Python. PostgreSQL conserva partidas y resultados;
Redis Streams distribuye envíos y Pub/Sub comunica veredictos. Hay panel admin,
salas de 2/3 participantes, modos Puntos/Rondas, ranking y decisiones manuales,
dificultades Inicial/Fácil/Medio, consentimiento para compartir código y retención
de snapshots. Hay editores y contratos de envío para Python, C++ y Java.

Los últimos commits incorporan lenguaje fijo por sala, snapshots por lenguaje,
actualización de dependencias, soluciones de referencia en tres lenguajes,
smokes de catálogo y torneo, E2E de AC y aislamiento de esquemas de integración.
El historial Git es la evidencia detallada de implementación, no una garantía de
que la infraestructura esté ejecutándose.

## Última comprobación y pendientes

Typecheck y lint aprobaron en la revisión del 17/12. La suite completa quedó
interrumpida; dentro del sandbox falló al abrir sockets (EPERM). No se confirmó
una regresión de código ni un resultado completo verde. La auditoría actual no
pudo consultar npm por DNS; los registros previos de cero vulnerabilidades deben
revalidarse. No había servicios escuchando en 3001/3002/3010/5433/6380.
VirtualBox informó falta de /dev/vboxdrv: recuperar el módulo compatible con el
kernel antes de intentar arrancar la VM.

Pendientes: repetir regresión, integración, E2E y auditoría; volver a medir latencia
del juez después de las optimizaciones; calibrar retos con participantes; preparar
staging, backups y despliegue. Power-ups y bracket no son requisitos cerrados.
La documentación local antigua puede contener reglas superadas: contrastar con
código, tests y decisiones del propietario. Confirmar especialmente duración de
Rondas e identidad administrativa antes de operar el concurso.

## Reconstrucción de la VM

Perfil conservado: VirtualBox x86_64, Ubuntu Server 24.04 cloud amd64, nombre
`duelodev-judge-dev`, usuario `judge`, 4 vCPU, 8192 MiB RAM, VDI dinámico
30720 MiB, SATA, NAT, SSH sólo 127.0.0.1:2222 -> guest:22. Sin carpetas compartidas,
USB, audio, portapapeles ni drag/drop. Docker rootless, daemon rootful desactivado.
El host necesita virtualización habilitada, RAM suficiente además de los 8 GiB
reservados, espacio para disco/cache/imágenes y módulo VirtualBox cargado.

Herramientas host requeridas: VBoxManage, curl, sha256sum, qemu-img, genisoimage,
OpenSSH, bash, tar; para la aplicación Node >=24, npm, Python y Docker Compose.
Los nombres de paquetes del host dependen de su distribución y kernel.

1. Clonar este repositorio y seleccionar la rama indicada. Ejecutar `npm ci`.
2. Crear una clave SSH local si no existe. Nunca subir su parte privada.
3. Ejecutar:

```bash
JUDGE_VM_MEMORY_MIB=8192 bash scripts/judge-vm-create.sh --ssh-public-key "$HOME/.ssh/id_ed25519.pub"
ssh -p 2222 judge@127.0.0.1 'cloud-init status --wait'
bash scripts/judge-vm-provision-rootless.sh
bash scripts/judge-vm-verify-rootless.sh
```

El script rechaza una VM/directorio existente. No los borres para forzarlo.
Si una clave host anterior ocupa el puerto 2222, verificar que corresponde a la
VM reemplazada antes de actualizar known_hosts. No desactivar la comprobación SSH.
El creador verifica SHA256 de Ubuntu, pero usa la imagen `current`; Docker y apt
también descargan versiones vigentes. Se reproduce el perfil y aislamiento, NO
una imagen binariamente idéntica. Para reproducibilidad exacta futura hay que
archivar imagen Ubuntu, checksum y versiones/digests fuera de Git.

4. Crear `.env` desde `.env.example`, regenerar secretos y revisar todas las
   variables requeridas. No reutilizar contraseñas de ejemplo para producción.
5. Ejecutar `npm run tournament:preflight`, después `npm run tournament:start`.
   El arranque del worker empaqueta juez/casos y prepara sus runtimes en la VM.
6. Ejecutar verificaciones rootless, smokes de sandbox, catálogo y worker de
   `scripts/judge-vm-*`. Revisar cada script antes de ejecutarlo: algunos realizan
   limpieza en directorios de prueba. Nunca apuntarlos a datos del usuario.
7. Repetir typecheck, lint, tests, build, integración con servicios desechables,
   auditoría npm y E2E con dos perfiles aislados. No ejecutar soluciones del juez
   directamente en el host. Arrancar una VM no demuestra S01–S20 aprobado.

## Qué NO recupera Git

Git conserva código, migraciones, catálogo/casos, soluciones y scripts. No conserva
.env, claves SSH, sesiones, discos VM, datos PostgreSQL/Redis, logs ni snapshots
locales. Recrear la VM NO recupera usuarios ni partidas. Si se requieren esos datos,
hacer dump PostgreSQL y respaldo Redis antes de eliminarlos y guardarlos cifrados
fuera del repo; probar restauración en servicios desechables. No eliminar la VM o
los volúmenes suponiendo que este commit contiene esos datos.

La VM se puede reconstruir desde el perfil anterior sin conservar su disco cuando
no se necesitan datos exclusivos de ella. Esta entrega no elimina ninguna VM.
