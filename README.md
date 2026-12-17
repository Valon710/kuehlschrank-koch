# Kühlschrank-Koch 🍳

Schreib auf, was im Kühlschrank liegt, und die KI macht ein Rezept daraus. Sie nimmt nur das, was du hast, plus Salz, Öl und Co. Jedes Rezept wird gespeichert, so entsteht mit der Zeit ein eigenes Kochbuch.

Ein Übungsprojekt aus der Weiterbildung zum KI-Manager (Woche 4: eigenes Projekt in fünf Tagen).

## So funktioniert es

```
Seite → n8n (Webhook) → OpenAI → Antwort an die Seite
                               → Supabase speichert das Rezept
Seite ← liest „Meine Rezepte“ direkt aus Supabase (nur lesen)
```

- **Seite:** eine einzige HTML-Datei, ohne Framework
- **KI:** OpenAI über n8n, mit festem Antwortformat (JSON-Schema)
- **Backend:** n8n, der geheime Schlüssel liegt nur dort
- **Datenbank:** Supabase mit Zeilenschutz (RLS). Schreiben darf nur n8n, die Seite darf nur lesen.
- **Hosting:** GitHub Pages

Mit `?demo` am Ende der Adresse läuft die Seite ohne Netz mit festen Beispielrezepten.

## Hinweis

Gespeicherte Rezepte sind für alle sichtbar. Bitte nur Zutaten eingeben, keine persönlichen Daten. Die Rezepte sind KI-Vorschläge: Auf Allergien und Garzeiten bitte selbst achten.
