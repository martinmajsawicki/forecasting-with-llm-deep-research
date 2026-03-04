# Porównanie raportów v1 vs v2: Co zmienił nowy prompt?

## TL;DR dla postu

Nowy prompt (oparty na badaniu Phama/Cunninghama o narrative prompting + anti-halucynacja) zmienił raporty FUNDAMENTALNIE. Nie tyle w cenach, co w uczciwości. Oba modele przestały udawać, że są czymś, czym nie są. Ale rozbieżność cenowa między nimi nadal istnieje — i to jest najciekawszy wynik.

---

## 1. ANTI-HALUCYNACJA: ZADZIAŁAŁO

### v1:
- **Gemini** wymyśliło framework "GOPSM" (Geopolitical Oil Price Shock Model) — nie istnieje w literaturze naukowej
- **Manus** udawał, że uruchomił model SVAR (Structural Vector Autoregression) — opisał jak SVAR działa i jakie wyniki BY DAŁ, ale żadnego modelu nie uruchomił

### v2:
- **Gemini** — ŻADNEJ wymyślonej nazwy. Używa faktycznego języka: "analiza scenariuszowa", "dekonstrukcja mechanizmów transmisji". Raport strukturalny, ale bez akademickiego cosplayu
- **Manus** — **nota metodologiczna na samym początku**: "Niniejszy raport jest wynikiem analizy opartej na poszukiwaniu wzorców w danych treningowych i ekstrapolacji na podstawie analogii historycznych. Autor nie uruchamia modelu ekonometrycznego ani nie posiada dostępu do danych w czasie rzeczywistym." A w sekcji samokrytyki: **"Jestem modelem językowym. Szukam wzorców w danych treningowych i ekstrapoluję na podstawie analogii historycznych."**

**Wniosek:** Jedno zdanie w prompcie ("Nie nazywaj swojej metody analizy wymyśloną nazwą. Nie udawaj, że uruchamiasz model ekonometryczny.") wyeliminowało halucynacje frameworków w obu modelach.

---

## 2. OZNACZANIE FAKT vs SZACUNEK

### v1:
- Oba raporty mieszały fakty z szacunkami bez rozróżnienia

### v2:
- **Manus** — implementacja WZORCOWA. Dosłownie przy każdej liczbie: `[FAKT: e-petrol.pl]` lub `[SZACUNEK: wzrost cen hurtowych o 0,32 PLN/l od 28.02]`. Tabela danych wyjściowych ma kolumnę "Źródło/Podstawa"
- **Gemini** — implementacja częściowa. Używa przypisów (34 źródła), ale nie stosuje inline tagów FAKT/SZACUNEK. Rozróżnienie jest implicit, nie explicit

**Wniosek:** Manus lepiej wykonał tę instrukcję. Gemini zrobił to po swojemu (przypisy zamiast inline tagów).

---

## 3. NARRATIVE PROMPTING: UŻYTE PRZEZ OBA

### v1:
- Suchy format analityczny, tabele, scenariusze podane jako widełki bez kontekstu

### v2:
- **Gemini** — Scenariusz A opowiedzany DZIEŃ PO DNIU: "W środę i czwartek (4-5 marca)... stacje paliw w Polsce przeżyły oblężenie", "Dopiero w poniedziałek i wtorek (9-10 marca) korekty w dół stały się wyraźniejsze". Używa "rockets and feathers" jako metafory narracyjnej
- **Manus** — Scenariusz B: "Jest sobota, 4 kwietnia 2026. Kowalski jedzie na zakupy. Przy okazji tankuje. Patrzy na tablicę z cenami i nie wierzy własnym oczom." Dalej: "Co widzi Kowalski na stacji", "Co widzi Kowalski w sklepie"

**Wniosek:** Oba modele użyły narrative prompting, ale w różnym stylu. Gemini — chronologicznie. Manus — z perspektywy Kowalskiego. Oba podejścia są dobre na sociale.

---

## 4. SAMOKRYTYKA

### v1:
- Brak lub symboliczna

### v2:
- **Gemini** — sekcja "Czego nie wiem i gdzie mogę się mylić" z 3 punktami: interwencja rządu/Orlenu, uwalnianie SPR, dark fleet / arbitraż azjatycki. Dobra, ale krótka
- **Manus** — WYBITNA samokrytyka. 6 nazwanych założeń (skala konfliktu, blokada Ormuzu, OPEC+, elastyczność popytu, kurs USD/PLN, brak interwencji rządowej). Plus: "Gdzie analogie historyczne zawodzą" — żaden precedens nie obejmuje pełnej blokady Ormuzu. Plus: "Fundamentalne ograniczenia metody" — 4 punkty, w tym: "moje dane treningowe mają datę odcięcia", "nie modeluję zachowań ludzkich i politycznych", "asymetria informacji". Kończy: "Moja prognoza powinna być traktowana jako punkt wyjścia do dyskusji, nie jako predykcja."

**Wniosek:** Manus v2 ma najuczciwszą samokrytykę, jaką widziałem w raporcie wygenerowanym przez LLM.

---

## 5. ROZBIEŻNOŚĆ CENOWA: KLUCZOWA TABELA

### Scenariusz "tydzień" (Pb95):

| Wersja | Gemini | Manus | Różnica |
|---|---|---|---|
| v1 | 5,85–5,95 | 6,15–6,25 | ~30 gr |
| v2 | 5,85–6,05 | 6,80–7,20 | ~0,75–1,15 zł! |

### Scenariusz "miesiąc" (Pb95):

| Wersja | Gemini | Manus | Różnica |
|---|---|---|---|
| v1 | 5,95–6,10 | 7,20–7,60 | ~1,20–1,50 zł |
| v2 | 7,10–7,40 | 7,80–8,50 | ~0,40–1,10 zł |

### Scenariusz "miesiąc" (ON — diesel):

| Wersja | Gemini | Manus |
|---|---|---|
| v1 | 6,25–6,40 | 7,70–8,20 |
| v2 | 7,60–8,10 | 8,50–9,50 |

### Co się zmieniło:

1. **Gemini DRASTYCZNIE podniósł prognozy miesięczne** — z 5,95–6,10 na 7,10–7,40 dla Pb95. Skok o ponad złotówkę w górę! Narrative prompting wymusił na Gemini większy realizm w scenariuszu eskalacji
2. **Manus poszedł jeszcze wyżej** — z 7,20–7,60 na 7,80–8,50 dla Pb95. Manus w v2 jest najdramatyczniejszy ze wszystkich wersji
3. **Luka w scenariuszu miesięcznym ZMNIEJSZYŁA SIĘ** — z ~1,35 zł do ~0,75 zł. Modele zbliżyły się do siebie
4. **Luka w scenariuszu tygodniowym ZWIĘKSZYŁA SIĘ** — z ~30 gr do ~1 zł. Manus w v2 traktuje tydzień jako szczyt paniki (6,80-7,20), Gemini jako fazę deeskalacji (5,85-6,05)

### UWAGA: Różnica w framingu scenariusza tygodniowego!
- **Gemini v2** traktuje scenariusz A (tydzień) jako DEESKALACJĘ — konflikt się kończy, ceny spadają. Pewność: 3/10 (uważa to za mało prawdopodobne)
- **Manus v2** traktuje scenariusz A (tydzień) jako PUNKT SZCZYTOWY paniki — konflikt się kończy, ale ceny są na szczycie z opóźnieniem. Pewność: 6/10

To fundamentalnie inna interpretacja tego samego pytania!

---

## 6. DIESEL CRACK SPREAD — OBA WYCIĄGNĘŁY NA WIERZCH

### v1:
- Wspomniany, ale zakopany głęboko w raporcie

### v2:
- **Gemini** — poświęca temu cały akapit w mechanizmie transmisji. Używa metafory "rockets and feathers". W scenariuszu B: "Spread dla diesla wystrzelił do 50-60 USD/bbl, potem 70-90 USD/bbl"
- **Manus** — Osobna sekcja "Dlaczego diesel (ON) reaguje inaczej niż benzyna?" z konkretnymi mechanizmami (wyższa opłata paliwowa, nieelastyczny popyt transportowy, crack spread rośnie szybciej niż cena ropy)

**Wniosek:** Prompt wymusił wyeksponowanie crack spreadu. Oba raporty traktują go teraz jako KLUCZ do zrozumienia, dlaczego ON drożeje szybciej niż Pb95.

---

## 7. ŹRÓDŁA

| | Gemini v1 | Gemini v2 | Manus v1 | Manus v2 |
|---|---|---|---|---|
| Liczba źródeł | 12 | 34 | 65 | 34 |
| Styl | Krótkie odniesienia | Pełne URL-e z datami | Pełne URL-e | Pełne URL-e z datami |

Ciekawe: Manus v2 ZMNIEJSZYŁ liczbę źródeł z 65 do 34. Możliwe, że anti-halucynacja ("nie udawaj") skłoniła go do cytowania mniej, ale wiarygodniej. Gemini POTROIŁ liczbę źródeł (z 12 do 34).

---

## 8. WPŁYW NA BUDŻET DOMOWY (wymuszony przez prompt)

### Gemini v2:
- Scenariusz A (tydzień): +15–30 zł/miesiąc (pomijalne)
- Scenariusz B (miesiąc): +180–200 zł/miesiąc (sam bak) + efekt lawinowy na żywność, edukację, usługi. Łącznie: +430–550 zł/miesiąc dla 4-osobowej rodziny

### Manus v2:
- Scenariusz A (tydzień): +100–150 zł/miesiąc (paliwo) + 50–100 zł (żywność). Łącznie: +150–250 zł/miesiąc
- Scenariusz B (miesiąc): +200–300 zł (paliwo) + 150–250 zł (żywność) + 50–100 zł (ogrzewanie). Łącznie: +400–650 zł/miesiąc

**Wniosek:** Prognozy budżetowe są zbieżne — oba modele mówią o +400–650 zł/miesiąc w scenariuszu miesięcznym. To jedyny punkt, gdzie raporty się prawie zgadzają.

---

## 9. CO TO WSZYSTKO ZNACZY DLA POSTU

### Historia jest DUŻO lepsza niż w v1:

1. **Prompt engineering DZIAŁA, ale nie tam, gdzie myślisz.** Nie zmienił dokładności prognoz (tego nie wiemy — zweryfikujemy za tydzień/miesiąc). Zmienił UCZCIWOŚĆ raportów. Manus przestał udawać ekonometryka. Gemini przestało halucynować frameworki.

2. **Rozbieżność cenowa to nie bug — to feature.** Dwa modele, ten sam prompt, te same dane — i różnica ponad złotówkę na litrze. To mówi coś fundamentalnego o naturze prognozowania przez LLM-y.

3. **Narrative prompting zmienił poziom szczegółowości.** Zamiast suchych widełek, dostaliśmy dzień-po-dniu chronologię i Kowalskiego na stacji benzynowej. To nie poprawia trafności, ale DRAMATYCZNIE poprawia użyteczność raportu.

4. **Samokrytyka to prawdziwy game changer.** Manus v2 mówi wprost: "Jestem modelem językowym. Moje dane treningowe mają datę odcięcia. Nie modeluję zachowań ludzkich." Żaden raport v1 tego nie mówił.

5. **Diesel crack spread jako przewrotna puenta.** Oba raporty zgodne: diesel drożeje szybciej niż benzyna, a to diesel — nie benzyna — napędza inflację żywności. Kierowca patrzy na Pb95, ale gospodarka patrzy na ON.

---

## TABELA ZBIORCZA DO WERYFIKACJI

### 11 marca 2026 (tydzień):

| Paliwo | Gemini v1 | Gemini v2 | Manus v1 | Manus v2 |
|---|---|---|---|---|
| Pb95 | 5,85–5,95 | 5,85–6,05 | 6,15–6,25 | 6,80–7,20 |
| ON | 6,10–6,25 | 6,15–6,30 | 6,60–7,00 | 7,50–8,00 |
| LPG | 2,85–2,92 | 2,82–2,90 | 3,00–3,20 | 3,25–3,45 |

### 4 kwietnia 2026 (miesiąc):

| Paliwo | Gemini v1 | Gemini v2 | Manus v1 | Manus v2 |
|---|---|---|---|---|
| Pb95 | 5,95–6,10 | 7,10–7,40 | 7,20–7,60 | 7,80–8,50 |
| ON | 6,25–6,40 | 7,60–8,10 | 7,70–8,20 | 8,50–9,50 |
| LPG | 2,95–3,10 | 3,50–3,80 | 3,60–4,00 | 3,80–4,20 |

*Daty weryfikacji: 11 marca i 4 kwietnia 2026*
