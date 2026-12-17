# DueloDev — empieza aquí

Esta carpeta es la documentación versionada para retomar el proyecto.

1. [Proyecto y funcionalidades](PROJECT.md): qué se construye y qué existe.
2. [Estado y próximos pasos](NEXT-STEPS.md): validaciones y orden recomendado.
3. [Recuperación del entorno](PROJECT-RECOVERY.md): requisitos, VM y límites del respaldo.

La rama principal de continuidad es `main`. El historial Git conserva los cambios
anteriores de `feat/semana-0-cimientos`. Las guías privadas de agentes no son
necesarias para clonar el código y siguen fuera de Git.

Un clon permite reconstruir una instalación nueva; no es un respaldo de datos.
Para conservar exactamente la instalación previa también hacen falta backups
cifrados de PostgreSQL/Redis, secretos, claves y, si se requiere identidad binaria,
las imágenes y versiones externas. No eliminar datos sin verificar esos respaldos.
