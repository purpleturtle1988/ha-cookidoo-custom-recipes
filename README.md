# Cookidoo – eigene Rezepte im Kalender

Temporärer Ersatz für die eingebaute Home-Assistant-Integration `cookidoo`
(Stand Home Assistant 2026.12.2).

**Unterschied zum Original:**

- Der Kalender `calendar.cookidoo_*` zeigt auch selbst erstellte Rezepte
  („Meine Kreationen“), die im Cookidoo-Wochenplan stehen.
- Die Termin-Beschreibung enthält neben `Total Time:` auch `URL:` (direkter
  Rezeptlink, bei Kreationen `/created-recipes/…`) und `Image:` (Bild), sofern vorhanden.

Technisch:

- `cookidoo-api` 0.18.4 → **0.19.0** (bringt `resolve_custom_recipes`)
- `calendar.py` und `coordinator.py`: `get_recipes_in_calendar_week(..., resolve_custom_recipes=True)`
- `calendar.py`: `recipe_to_event` schreibt `URL:`/`Image:` in die Beschreibung
- Sonst unverändert übernommen aus `homeassistant/components/cookidoo` (Apache-2.0).

**Entfernen**, sobald Home Assistant die Option selbst nutzt: im Marketplace
deinstallieren und Home Assistant neu starten – danach greift wieder die
eingebaute Integration, die Einträge und Entitäten bleiben erhalten.
Achtung: Dann fehlen `URL:`/`Image:` wieder, der n8n-Workflow fällt auf die Namenssuche zurück.
