# Home Assistant: Godzinowe ceny energii RCE (PSE) i TGE RDN — bez klucza API

![Prosto24.com × Home Assistant — RCE PSE & TGE RDN](./preview.jpg)

Gotowa, darmowa integracja REST dla **Home Assistant** pobierająca aktualne stawki **RCE** (Rynkowa Cena Energii z PSE S.A.) oraz **TGE RDN / SDAC** z otwartego endpointu [Prosto24.com](https://prosto24.com/).

- **Bez rejestracji i bez klucza API**
- **Wszystkie 24 godziny na dziś + 24 godziny na jutro** (publikowane przez PSE po ok. 13:35–14:15 CET/CEST)
- **Gotowe metryki:** bieżąca cena netto/brutto, minimum/maximum doby, najtańsze 3-godzinne okno (`best_3h_window`), liczba kwadransów z ujemną ceną (`negative_slots`)
- Lekki JSON z cache (nie obciąża `api.raporty.pse.pl`)

## Źródła i narzędzia online
- Podgląd na żywo: https://prosto24.com/
- Giełda TGE RDN / SDAC (z wyborem OSD): https://prosto24.com/rce/tge/
- Miks energetyczny Polski (OZE & KSE): https://prosto24.com/oze-na-zywo/
- Darmowe widżety HTML/SVG na stronę: https://prosto24.com/widzety/
- Otwarty endpoint JSON: `https://prosto24.com/api/rce.json`

## Instalacja w 2 minuty

1. Skopiuj plik [`prosto24-rce.yaml`](./prosto24-rce.yaml) do folderu `/config/packages/prosto24_rce.yaml` (lub wklej sekcję `rest:` bezpośrednio do `configuration.yaml`).
2. Jeśli korzystasz z `packages`, upewnij się, że w `configuration.yaml` masz:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Sprawdź konfigurację (**Narzędzia deweloperskie → YAML → Sprawdź konfigurację**) i zrestartuj Home Assistant.

## Utworzone encje (sensory)

| Encja | Opis |
|---|---|
| `sensor.rce_teraz_netto` | Bieżąca godzinowa stawka RCE netto [zł/kWh] |
| `sensor.rce_teraz_brutto` | Bieżąca godzinowa stawka RCE brutto (+23% VAT) [zł/kWh] |
| `sensor.tge_sdac_teraz_netto` | Bieżąca stawka giełdowa TGE RDN / SDAC netto [zł/kWh] |
| `sensor.rce_dzis_min` | Najniższa cena dzisiejsza [zł/kWh] (atrybut: `min_hour`, `best_3h_window`) |
| `sensor.rce_dzis_srednia` | Średnia cena dzisiejsza [zł/kWh] |
| `sensor.rce_dzis_max` | Najwyższa cena dzisiejsza [zł/kWh] (atrybut: `max_hour`) |
| `sensor.rce_ujemne_kwadranse` | Liczba 15-min okresów z ceną < 0 zł dzisiaj |
| `sensor.rce_jutro_srednia` | Średnia cena na jutro (po publikacji PSE) [zł/kWh] |

## Przykładowa automatyzacja

Zobacz plik [`automation-example.yaml`](./automation-example.yaml):
- automatyczne włączanie bojlera C.W.U. / ładowarki EV przy ujemnych cenach RCE,
- powiadomienie na telefon z najtańszym 3-godzinnym oknem dnia.

## Struktura danych `/api/rce.json`

```json
{
  "source": "PSE S.A. (api.raporty.pse.pl) via Prosto24.com",
  "todayDate": "2026-12-23",
  "tomorrowDate": "2026-12-24",
  "todaySummary": {
    "min_netto_kwh": 0.433,
    "min_hour": "23:00",
    "avg_netto_kwh": 0.7229,
    "max_netto_kwh": 0.9072,
    "max_hour": "14:00",
    "negative_slots": 0,
    "best_3h_window": "21:00 – 00:00",
    "best_3h_avg_kwh": 0.4892
  },
  "todayHourly": [
    {
      "hour_idx": 0,
      "period_label": "00:00 - 01:00",
      "rce_netto_kwh": 0.7626,
      "rce_brutto_kwh": 0.938,
      "rce_mwh": 762.57,
      "csdac_netto_kwh": 0.8151
    }
  ]
}
```

## Uwaga
Dane pochodzą z publicznego API Polskich Sieci Elektroenergetycznych (`api.raporty.pse.pl`) i mają charakter informacyjny. W rozliczeniach prosumenta (Net-Billing) oraz taryfach dynamicznych pamiętaj o VAT, ewentualnej marży sprzedawcy i stawkach dystrybucyjnych OSD.

---

**EN Summary:** Free, no-key Home Assistant REST integration for Poland's hourly RCE (PSE S.A.) and TGE RDN / SDAC electricity prices via `https://prosto24.com/api/rce.json`.

**Licencja:** MIT
