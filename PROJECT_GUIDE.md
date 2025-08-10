# Guía para agregar un proyecto nuevo

1) Crea una rama de trabajo
```bash
git switch -c feature/nombre-proyecto
```

2) Crea la carpeta del proyecto (elige supply_chain o tenis)
```
supply_chain/mi_proyecto/
tenis/mi_proyecto/
```
Incluye:
- `README.md` del proyecto
- `notebooks/` con Jupyter (si aplica)
- `scripts/` para Python/SQL
- `data_sample/` (muestras pequeñas, no datos sensibles)
- `exports/` (gráficas, capturas de dashboards)

3) Documenta en el README del proyecto:
- Problema y contexto
- Dataset y fuente
- Metodología (pasos y decisiones)
- Resultados (métricas, capturas)
- Limitaciones y próximos pasos

4) Commit y push
```bash
git add -A
git commit -m "feat(proyecto): estructura inicial y README"
git push -u origin feature/nombre-proyecto
```

5) Pull Request
- Abre PR en GitHub → solicita revisión (si trabajas con alguien) → Merge a `main`.

6) Actualiza README principal
- Agrega el proyecto a la sección “Proyectos destacados” con enlace.
