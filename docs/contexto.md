# Contexto: NóminaTurno Pro (turnos 24/7 y liquidación de nómina)

## La app
- App web para calcular turnos rotativos 24/7 y la nómina quincenal (recargos, horas extras, dominicales y festivos, auxilios y deducciones).
- Publicada en Netlify (nominaturno.netlify.app), conectada a este repositorio: se usa para compartirla con compañeros que no usan Claude.
- El repositorio es público, así que también se puede ver con GitHub Pages si se activa.
- Es instalable como app (PWA) y funciona sin internet. Los datos de cada persona se guardan en su navegador (`localStorage`).

## Archivos
- `index.html` (~83 KB): toda la app (HTML, CSS y JavaScript en un solo archivo).
- `sw.js`: guarda la app para que abra sin internet. **Hay que subir la versión de `CACHE` (ej. `nominaturno-v9` → `v10`) cada vez que se cambie la app**, para que los celulares reciban la actualización.
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`: para instalarla como app.

## Cómo funciona
- Configuración: cargo (`ROLES`), cuadrilla o grupo (Turno 1 a 4, desfasados 0, +7, +14 y +21 días) y bloque del día; ciclo de 28 días.
- Turnos: Mañana D (6 a. m.–2 p. m.), Tarde T (2 p. m.–10 p. m.), Noche N (10 p. m.–6 a. m.), turnos de 12 h día/noche y descansos (O).
- Calendario del mes con detalle por día: permutas o turnos manuales y horas extras diurnas y nocturnas.
- Liquidación por quincena (1–15 y 16–fin de mes): salario básico quincenal, horas base mensuales, recargo nocturno (RN), dominical/festivo diurno (DFD) y nocturno (DFN) con porcentajes editables, festivos de Colombia (`HOLIDAYS_CO`), auxilios (transporte, alojamiento, marcha, traslado) y deducciones de salud y pensión.
- Exporta a CSV. Funciones principales: `getShiftForDate`, `calcDaySurcharges`, `calcQuincena`, `calcCustomHours`, `exportCSV`, `applySync`.

## Reglas para trabajar
- Preguntar antes de subir cambios a GitHub: cada subida a `main` hace que Netlify publique y gasta créditos. Para subir solo documentación sin publicar, poner `[skip ci]` en el mensaje del commit.
- `index.html` está en un solo archivo: conviene dividirlo en `css/` y `js/` (con scripts normales, no módulos, para que abra con doble clic) para que cada cambio lea menos.
- Responder en español, claro y sencillo; cuidar el gasto de tokens.

## Pendientes / ideas
- Dividir `index.html` en varios archivos.
