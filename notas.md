Dia 1: instale y configue Git
git status muestra el estado de los archivos
git add prepara los cambios para el commit
git commit guarda los cambios en el historial local
git log muestra el historial de commits
git push sube los commits a GitHub
git pull trae los cambios desde github
git clone descarga un repositorio completo
el hash es el identificador unico de cada commit
HEAD marca en que commit estoy parado

## Día 1/1/27: merge y conflictos

- Fast-forward: tipo de merge en el que Git mueve el puntero de la rama de destino hasta el último commit de la otra rama, sin crear un commit de fusión nuevo

- Merge commit: commit que une dos o mas ramas en un mismo punto

- Conflicto: aparece cuando Git no puede combinar los cambios automáticamente, por ejemplo cuando dos ramas modifican la misma línea del mismo archivo

- Cómo se resuelve: git status para ver el archivo en conflicto, abrirlo, dejar una sola versión y borrar las marcas, git add y git commit

- Error que tuve: escribí mal un mensaje de commit ("Cambion"); como ya estaba subido no se corrige, la próxima leo antes de confirmar

