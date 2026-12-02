# Cuestionarios archivados

Estos cuestionarios no están en `preguntas/`, así que no aparecen en QuestApp.

La aplicación quedó con dos bloques de Anatomía Patológica C2:

- **C2 Clase**: 13 sets construidos solo con las diapositivas del profesor (12 capítulos
  y el banco de 399).
- **C2 23 a 26**: los cuatro capítulos que no tienen clase (Mama, Endocrino, Piel y
  Huesos). Salen del banco principal, con cita del Robbins, porque no hay diapositivas
  de esos temas.

Todo lo demás quedó aquí: el C1, el banco principal completo del C2, el banco extra y
los cuestionarios de otros ramos.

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
