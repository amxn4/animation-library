# Animation- und Video-Bausteine

Gesammelt am 2026-12-12. Antwort auf die Frage: welche Plattformen nutzen Leute,
die Animation und Video *mit Code* machen — und was davon liegt offen.

## Inhalt

| Ordner | Was | Menge | Lizenz |
|---|---|---|---|
| `components/` | Remotion-Komponenten: Transitions, Text-Reveals, Szenen | 940 | siehe unten |
| `effects/` | HTML/CSS/JS-Motion-Effekte (Cursor, Hover, Übergänge) | 55 | siehe unten |
| `hyperframes/` | HyperFrames-Framework (HTML/CSS → MP4), Quellbaum | – | Apache-2.0 |
| `docs/` | Anleitungen, Agent-Skill, Design-Regeln | – | – |

## Woher

**Remocn** (remocn.dev) — "shadcn/ui für Remotion", 2.2k Sterne. Registry offen,
`/r/<name>.json` liefert `files[].content` ohne Login oder Limit. Das ist die
zentrale Quelle hier, alle 940 ohne Fehlschlag geholt.

**Effect Atlas** (github.com/effect-atlas/effect-atlas) — offenes Repo mit 55
Effekten als eigenständige HTML-Demos.

**HyperFrames** (github.com/heygen-com/hyperframes, Apache-2.0) — nimmt HTML/CSS
und rendert MP4.

## Nutzung

Remocn-Komponenten sind für Remotion (React). Einbau über die Registry:
`npx shadcn@latest add https://remocn.dev/r/<name>.json` — oder direkt die Datei
aus `components/` nehmen. Voraussetzung: `remotion` installiert.

Die Effekte in `effects/` sind eigenständig: `index.html` im Browser öffnen, CSS
und JS in das eigene Projekt übernehmen.

## Lizenzhinweis

Remocn und Effect Atlas stehen unter eigenen Bedingungen (im Effect-Repo teils
pro Effekt als `*.LICENSE.txt` hinterlegt). Vor kommerzieller Nutzung die
jeweilige Datei prüfen. HyperFrames ist Apache-2.0.

## Abgrenzung

Das sind **Code-Bausteine**, keine Video-Generierung im Sinne von "Text rein, Video raus".
Wer KI-Video will, ist bei Runway, Pika oder Veo — die liefern aber MP4, keinen Code.
Remotion ist der Weg, Video als Code zu *schreiben*.
