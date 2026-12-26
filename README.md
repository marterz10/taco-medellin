# ¿Hoy se arma el taco?

Says whether an event at Estadio Atanasio Girardot may jam the neighborhood. It does not measure traffic. All times are Medellín time.

Main answer: **SÍ / HOY / MAÑANA** (confirmed event), **NO** (none confirmed, calendar checked in the last 7 days), **NO SE SABE** (missing hour or stadium on a possible match day, or an old calendar), **SIN DATOS** (calendar unreadable).

## Weekly job
Check the fixtures and concerts, edit `eventos.js`, and set `revisado` to today. After 7 days without this the page stops saying NO.

## Events
- Timed event: `horaConfirmada: true`, `inicio: "2027-01-23T19:30:00-05:00"`, and remove `estadioConfirmado: false` once the stadium is official. Only use a published time and replace the source link.
- Untimed event: `inicio: null`, plus `desde` and `hasta` (`"2027-01-22"`). It disappears after `hasta`.
- Timed events disappear when their estimated exit window ends. If a match moves away from the Atanasio, delete it.

## Optional backup copy of closures
Only needed if the live page says "No pudimos leer el mapa de la Alcaldía".
1. Upload `leer_cierres.py` to the repository root.
2. Add file → Create new file → name it `.github/workflows/cierres.yml` → paste the contents of `cierres.yml` → Commit.
3. Actions → Read closures → Run workflow.
4. Green: `cierres.json` appears and the page uses it when the live map fails. Red: the city may be blocking GitHub, and the log says why.

It runs about hourly (GitHub can delay it, and pauses schedules after 60 days without repository activity).

`?demo=1` shows a fake match with a warning banner.
