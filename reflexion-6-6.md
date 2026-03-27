## Reflexión sobre git cherry-pick

1. git cherry-pick permite aplicar commits específicos de una rama a otra sin traer toda la rama.

2. Diferencias:
- merge: une ramas completas
- rebase: reescribe el historial
- cherry-pick: copia commits concretos

3. Situaciones donde usarlo:
- Aplicar un hotfix en producción
- Recuperar un commit hecho en la rama equivocada
- Reutilizar un cambio pequeño en varias ramas

4. Uso con moderación:
Puede duplicar commits y complicar el historial si se usa demasiado.
