# Voorbeeldcode bij *Claude & Home Assistant van A tot Z*

Alle YAML uit het boek, klaar om te kopiëren. Gemaakt voor Home Assistant 2026.12.

**Kopiëren alleen is niet genoeg.** Elke installatie heeft andere namen. Vervang de namen uit de laatste kolom door die van jezelf. Je vindt ze bij **Instellingen > Apparaten en diensten > Entiteiten**.

## Zo gebruik je een voorbeeld

1. Maak een back-up.
2. Open het bestand en kopieer de inhoud.
3. Maak een nieuwe automatisering, open het menu met de drie puntjes en kies **Bewerken in YAML**.
4. Plak de code en vervang de namen.
5. Sla op en test. Blijf erbij als er iets schakelt.

Staat er in de tabel een andere plek dan *nieuwe automatisering*, plak de code dan daar. Staat er in `configuration.yaml` al een regel `template:`, zet de nieuwe regels dan daaronder en herhaal die eerste regel niet. Controleer daarna de configuratie bij **Hulpmiddelen > YAML**.

## Bestanden, en wat je moet vervangen

| Bestand | Waarvoor | Waar plak je het | Vervang of maak |
|---|---|---|---|
| `bouwproject_01_container.yaml` | Bouwproject 1: Container aan de weg. Herinnert twee keer, tenzij de container al buiten staat. | nieuwe automatisering | `input_boolean.container_buiten`, `notify.mobile_app_telefoon` |
| `bouwproject_02_planten.yaml` | Bouwproject 2: Dorstige planten. Meldt eenmaal per dag welke planten water nodig hebben. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.vochtigheid_ficus`, `sensor.vochtigheid_varen` |
| `bouwproject_03_badkamer.yaml` | Bouwproject 3: Badkamer ventileren. Vergelijkt de badkamer met de gang en stopt na een uur. | nieuwe automatisering | `sensor.luchtvochtigheid_badkamer`, `sensor.luchtvochtigheid_gang`, `switch.ventilator_badkamer` |
| `bouwproject_04_vakantie.yaml` | Bouwproject 4: Vakantieverlichting. Lamp aan rond zonsondergang en uit rond half elf, elke avond anders. | nieuwe automatisering | `input_boolean.vakantie`, `light.lamp_woonkamer` |
| `bouwproject_05_nachtlampje.yaml` | Bouwproject 5: Nachtlampje. Zacht licht na een druk op de knop, twintig minuten lang. | nieuwe automatisering | `input_button.nachtlampje`, `light.lamp_slaapkamer` |
| `bouwproject_06_ochtendbericht.yaml` | Bouwproject 6: Ochtendbericht. Een kort overzicht op werkdagen, zonder AI. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.open_ramen` (zie `hoofdstuk_07_sensoren.yaml`), `sensor.temperatuur_buiten` |
| `bouwproject_07_vriezer.yaml` | Bouwproject 7: Vriezer te warm. Meldt een warme of stille vriezersensor en herhaalt hooguit zes keer. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.temperatuur_vriezer` |
| `bouwproject_08_frisse_lucht.yaml` | Bouwproject 8: Frisse lucht. Tip om te luchten, hooguit eens in de twee uur. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.co2_woonkamer` |
| `bouwproject_09_filter.yaml` | Bouwproject 9: Filter vervangen. Herinnert na negentig dagen, en daarna elke week. | nieuwe automatisering | `input_datetime.filter_vervangen`, `notify.mobile_app_telefoon` |
| `bouwproject_10_weekverslag.yaml` | Bouwproject 10: Weekverslag. Claude vat zondag de week samen. Lukt dat niet, dan komen de kale feiten. | nieuwe automatisering | `ai_task.claude_ai_task`, `notify.mobile_app_telefoon`, `sensor.stroom_deze_week`, `sensor.stroom_vorige_week` |
| `hoofdstuk_05_raam_open_bij_kou.yaml` | Hoofdstuk 5: Raam slaapkamer open bij kou. Meldt een open raam, ook als het pas later koud wordt. | nieuwe automatisering | `binary_sensor.raam_slaapkamer`, `notify.mobile_app_telefoon`, `sensor.temperatuur_buiten` |
| `hoofdstuk_07_sensoren.yaml` | Hoofdstuk 7: Twee sensoren: gemiddelde temperatuur en open ramen. | `configuration.yaml` | `binary_sensor.raam_badkamer`, `binary_sensor.raam_slaapkamer`, `sensor.temperatuur_keuken`, `sensor.temperatuur_woonkamer` |
| `hoofdstuk_08_film_klaar_script.yaml` | Hoofdstuk 8: Film klaar. Zet de lampen terug zoals ze voor de film waren. | nieuw script | `input_boolean.filmavond`, `scene.voor_de_film` (zie `hoofdstuk_08_filmavond_script.yaml`) |
| `hoofdstuk_08_filmavond_script.yaml` | Hoofdstuk 8: Filmavond. Onthoudt de lampen, dimt de kamer en zet de eettafel uit. | nieuw script | `input_boolean.filmavond`, `light.lamp_eettafel`, `light.lamp_woonkamer` |
| `hoofdstuk_09_blueprint_te_lang_open.yaml` | Hoofdstuk 9: Blueprint *Te lang open*. | `blueprints/automation/smartrevolutions/te_lang_open.yaml` | – |
| `hoofdstuk_09_gebruik_achterdeur.yaml` | Hoofdstuk 9: Achterdeur te lang open. | nieuwe automatisering | `binary_sensor.achterdeur`, `notify.mobile_app_telefoon` |
| `hoofdstuk_10_dashboard_vandaag.yaml` | Hoofdstuk 10: Dashboard *Vandaag*. | dashboard, ruwe configuratie-editor | `binary_sensor.achterdeur`, `input_boolean.container_buiten`, `light.lamp_woonkamer`, `script.filmavond` (zie `hoofdstuk_08_filmavond_script.yaml`), `sensor.gemiddelde_temperatuur_beneden` (zie `hoofdstuk_07_sensoren.yaml`), `sensor.open_ramen` (zie `hoofdstuk_07_sensoren.yaml`) |
| `hoofdstuk_11_avondbericht.yaml` | Hoofdstuk 11: Avondbericht. Claude maakt van een paar feiten een leesbaar bericht. | nieuwe automatisering | `ai_task.claude_ai_task`, `binary_sensor.achterdeur`, `notify.mobile_app_telefoon`, `sensor.open_ramen` (zie `hoofdstuk_07_sensoren.yaml`), `sensor.temperatuur_buiten` |
| `hoofdstuk_15_tuinlamp_uit.yaml` | Hoofdstuk 15: Tuinlamp uit. Zet de tuinlamp om elf uur uit, als hij nog aan is. | nieuwe automatisering | `light.lamp_tuin` |

Namen die beginnen met `input_` zijn helpers. Die maak je zelf bij **Instellingen > Apparaten en diensten > Helpers**. Staat er *zie* achter een naam, dan maakt dat andere bestand hem. `ai_task.claude_ai_task` komt van de Anthropic-integratie; daarvoor heb je een API-sleutel met tegoed nodig (hoofdstuk 11).

## Goed om te weten

- De code is getest in Home Assistant 2026.12.3 met nagebootste apparaten, niet met echte. Het avondbericht en het weekverslag zijn ook getest met een echte API-sleutel. Test zelf met je eigen apparaten.
- Correcties en wijzigingen staan op [smartrevolutions.nl/boeken](https://smartrevolutions.nl/boeken).
- Zet nooit wachtwoorden, tokens of je adres in een bestand dat je deelt.

Een onafhankelijke uitgave, niet verbonden aan of goedgekeurd door Anthropic, Home Assistant of de Open Home Foundation.

© Smart Revolutions Publishing · [smartrevolutions.nl](https://smartrevolutions.nl)
