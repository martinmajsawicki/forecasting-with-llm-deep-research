# Research: LLM-y jako prognostycy — stan badań 2025-2026

## NAJWAŻNIEJSZE ODKRYCIA (dla naszego postu)

### 1. LLM-y zbliżają się do poziomu superforecasterów
**ForecastBench (ICLR 2025)** — dynamiczny benchmark porównujący LLM-y z ludzkimi superforecasterami na pytaniach z Metaculus:
- Superforecasterzy: Brier score 0.081
- GPT-4.5: Brier score 0.101
- Prognozowane zrównanie: koniec 2026
- https://www.forecastbench.org/

**AIA Forecaster (2025)** — pierwszy system LLM, który DORÓWNAŁ superforecasterom (multi-agent, nie sam prompting):
- https://arxiv.org/abs/2511.07678

### 2. Prompt engineering... NIE DZIAŁA (dla prognozowania)
**arXiv:2506.01578 (czerwiec 2025)** — przetestowano 38 promptów na Claude 3.5, GPT-4o, Llama 405B:
- Minimalne prompty dają podobne wyniki jak rozbudowane
- Bayesian reasoning w prompcie POGARSZA trafność
- Wniosek: to nie prompt, a architektura i dane decydują o jakości prognozy
- https://arxiv.org/pdf/2506.01578

### 3. Lookahead bias — ŻADEN model nie przeszedł testu
**arXiv:2512.23847 (grudzień 2025)** — kluczowe badanie:
- Opracowano test "Lookahead Propensity" (LAP) mierzący, czy LLM "pamięta" dane z okna treningowego
- ŻADEN z testowanych modeli nie przeszedł testu — ich trafność koreluje z obecnością danych w treningu
- Wiele opublikowanych wyników prawdopodobnie zawyża realną skuteczność
- https://arxiv.org/abs/2512.23847

### 4. LLM-y lepsze przy czarnych łabędziach, gorsze na co dzień
**LLMs vs. Econometric Models for GDP Nowcasting (2025)** — Banque de France porównała ChatGPT, Gemini, Claude z własnymi modelami:
- W normalnych warunkach: ekonometria wygrywa
- Przy szokach (COVID): LLM-y reagują szybciej i trafniej
- https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5305389

### 5. Inflacja — LLM-y dorównują profesjonalnym analitykom
**Generating Inflation Expectations with LLMs (2025)** — porównanie z Survey of Professional Forecasters (SPF):
- LLM-y porównywalne z SPF, czasem lepsze
- Ale: wykazują ludzkie biasy (np. nadwrażliwość na ceny żywności)
- https://www.sciencedirect.com/science/article/abs/pii/S0304393225001308

### 6. Federal Reserve zbadał temat oficjalnie
**FEDS 2025-044** — oficjalny paper Fed:
- LLM-y poproszono o "udawanie prognosty z dnia X"
- Trafność spada przy knowledge cutoff (błędy się podwajają)
- LLM-y nie łapią szybkich zmian w danych ekonomicznych
- https://www.federalreserve.gov/econres/feds/files/2025044pap.pdf

### 7. Foundation models (Chronos, TimeGPT, Moirai) — nowa klasa
**MDPI 2025** — zero-shot modele na danych makro:
- Dorównują BVARom i modelom czynnikowym BEZ fine-tuningu
- Lepiej odbudowują się po szokach
- To NIE są LLM-y tekstowe — to modele trenowane na szeregach czasowych
- https://www.mdpi.com/2504-4990/7/4/135

---

## CO TO ZMIENIA DLA NASZEGO EKSPERYMENTU

1. **Badanie o prompt engineering (arXiv:2506.01578) podważa tezę o narrative prompting.** Pham/Cunningham 2024 mówili, że narracja pomaga. Ale nowsze badanie z 2025 mówi: prompt ma minimalny wpływ. Rozwiązanie: te badania testowały RÓŻNE rzeczy — Pham testował format odpowiedzi (narracja vs. direct), a badanie z 2025 testowało INSTRUKCJE (np. "bądź bayesowski"). To nie jest sprzeczność, ale wymaga ostrożności w narracjipostu.

2. **Lookahead bias jest realnym problemem.** Jeśli modele "prognozują" cenę ropy, a w danych treningowych mają raporty z marca 2026 — to nie prognozują, tylko pamiętają. Nasz eksperyment jest o tyle ciekawy, że pyta o PRZYSZŁE ceny (tydzień/miesiąc naprzód), więc lookahead nie ma zastosowania. To autentyczny test.

3. **LLM-y przy szokach > LLM-y w normalnych warunkach.** Banque de France to potwierdziła. Wojna w Iranie to szok — więc teoretycznie to jest scenariusz, w którym LLM-y mogą być lepsze niż zwykle.

4. **ForecastBench daje nam ramy odniesienia.** Brier score ~0.10 dla GPT-4.5 vs 0.08 dla superforecasterów. Luka jest mała i się zamyka. Ale to dotyczy pytań binarnych (tak/nie), nie konkretnych cen.
