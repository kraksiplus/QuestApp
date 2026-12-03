# Cuestionarios archivados

Estos cuestionarios no están en `preguntas/`, así que no aparecen en QuestApp.

La aplicación quedó con el bloque de Neurociencias C1 (6 sets, 320 preguntas):

- **Neurociencia Psico**: dos sets de 60 preguntas sobre los caps. 2, 4 y 7.
- **Repaso oral**: dos sets de 60 preguntas (mecanismos y estructura; casos y clínica).
- **Altman**: 20 preguntas sobre neurogénesis adulta.
- **Purves**: 60 preguntas sobre canales iónicos y desarrollo temprano del encéfalo.

Todo lo demás quedó aquí: los dos bloques de Anatomía Patológica C2 (C2 Clase y
C2 23 a 26), el banco principal completo del C2, el banco extra y los cuestionarios
de otros ramos.

## Reactivar

Mueve el archivo de vuelta y regenera el manifiesto:

```bash
mv "archivo/<archivo>.json" preguntas/
node scripts/generar-manifest.mjs
```

Para reactivar un bloque completo, por ejemplo el banco principal del C2:

```bash
mv archivo/Anatomia\ Patologica\ C2\ -\ *.json preguntas/
node scripts/generar-manifest.mjs
```
