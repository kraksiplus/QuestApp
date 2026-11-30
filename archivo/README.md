# Cuestionarios archivados

Estos cuestionarios salieron de la aplicación para dejar solo los certámenes de
Anatomía Patológica (C1 y C2). No están en `preguntas/manifest.json`, así que no
aparecen en QuestApp.

Para reactivar uno, muévelo de vuelta a `preguntas/` y regenera el manifiesto:

```bash
mv "archivo/<archivo>.json" preguntas/
node scripts/generar-manifest.mjs
```
