# Git & GitHub – Guía rápida

## 0) Instalar y configurar
- **Git**: en macOS suele venir; si no: `xcode-select --install`
- Configurar identidad:
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

## 1) Flujo diario (VS Code)
1. Abre la carpeta del repositorio.
2. Crea/edita archivos.
3. Revisa cambios (Source Control).
4. `git add -A`  (o botón “+” en VS Code)
5. `git commit -m "Mensaje claro"`
6. `git pull`  (traer cambios remotos)
7. `git push`  (subir tus cambios)

## 2) Crear repo local y conectarlo a GitHub
```bash
git init
git add -A
git commit -m "init: estructura de portafolio"
git branch -M main
git remote add origin https://github.com/USUARIO/data-portfolio.git
git push -u origin main
```
> Consejo: si te pide autenticación, usa un **Personal Access Token** en lugar de contraseña.

## 3) Ramas (features)
```bash
git switch -c feature/proyecto-otd
# ...trabaja...
git add -A
git commit -m "feat(otd): primer dashboard y notas"
git push -u origin feature/proyecto-otd
# Luego en GitHub: Pull Request → Merge a main
```

## 4) Git LFS (para .pbix, .twbx, .zip, etc.)
```bash
git lfs install
git lfs track "*.pbix" "*.pbit" "*.twbx" "*.hyper" "*.zip" "*.mp4"
git add .gitattributes
git commit -m "chore: habilitar LFS para binarios pesados"
```

## 5) Solución de errores comunes
- **Merge conflict**: abre el archivo en VS Code, elige “Accept Current/Incoming/Both”, guarda y `git add`, `git commit`.
- **Push rechazado** (`rejected`): haz `git pull --rebase origin main` y luego `git push`.
- **Auth fallida**: crea un **Personal Access Token** (GitHub → Settings → Developer settings → PAT) y usa ese token cuando te pida password.
- **Archivo muy grande**: habilita LFS (arriba) o añade a `.gitignore` si no debe versionarse.
- **Rama equivocada**: `git switch main` o `git switch -c feature/nueva` para crear otra.

## 6) Estructura recomendada de commits
- `feat:` nueva funcionalidad
- `fix:` corrección
- `chore:` mantenimiento (deps, config)
- `docs:` documentación
- `refactor:` cambios internos sin nuevas features

## 7) README con valor
Incluye: objetivo, dataset, pasos para replicar, resultados, capturas, conclusiones y próximos pasos.
