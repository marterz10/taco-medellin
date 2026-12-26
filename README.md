# ¿Hoy se arma el taco?

A one-page phone site for people near Estadio Atanasio Girardot in Medellín (Laureles, Estadio, Florida Nueva, la 70). The title means "Is there going to be a traffic jam today?" It gives one answer from the events in `eventos.js`, then shows any matching closures from the city map. Arrival and exit times are estimates, not official closures. All times are Medellín time.

**On 25 Dec 2026 the default answer is NO. This is correct:** no kickoff exists yet for Liga BetPlay 2027-I, so it only appears under "Próximo" (upcoming).

**Demo:** add `?demo=1` to the address to see a fake match in the yes-state, with a banner saying it is not happening.

## Add a match

To add a real match, edit only `eventos.js`. Duplicate an object. Set `horaConfirmada` to `true` only if a real source published the clock time. `inicio` must look like `2027-02-01T19:30:00-05:00`. Put the source URL in `fuenteUrl`. Only add it if the event is at Estadio Atanasio Girardot. Away games do not count. If the day is known but the hour is not, set `inicio` to `null`, `horaConfirmada` to `false`, and write the day in `fechaTexto`. Then commit to GitHub. The page updates on refresh. Do not guess a time.

Details:

- An object is everything from `{` to `}`. Put a comma between objects.
- Give each one a new `id`. Set `tipo` to `"partido"` (match) or `"concierto"` (concert). Keep `lugar` as `"Estadio Atanasio Girardot"`.
- `titulo` is the team or artist names. `detalle` can be `""`.
- For `fechaTexto`, use this pattern: `"6 de febrero de 2027"`. Months: enero, febrero, marzo, abril, mayo, junio, julio, agosto, septiembre, octubre, noviembre, diciembre.
- Delete entries without an hour once they are out of date. The page cannot tell that they have passed. This includes the 2027-I placeholder once you add real matches.
- Change `revisado` to the day you checked the calendar.
- An event without an hour never changes the main answer, even on its own day.

## Upload

1. GitHub → New repository → name `taco-medellin` → Public → Create
2. Upload `index.html`, `eventos.js`, `manifest.webmanifest`, `README.md` → Commit
3. Settings → Pages → Branch `main` → folder `/ (root)` → Save
4. Wait two minutes. Open `https://YOURNAME.github.io/taco-medellin/` on your phone
5. Open the same URL plus `?demo=1` to see the pink yes-state
6. iPhone: Share → Add to Home Screen
