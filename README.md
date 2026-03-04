# Forecasting with LLM Deep Research

![Ilustracja: Nano Banana](Statue-of-Liberty-tanking-AIgen.png)

Eksperyment: czy systemy AI typu Deep Research (Gemini, Manus) przewidzą ceny paliw w Polsce w kontekście wojny USA/Izrael-Iran (luty-marzec 2026)?

Nie jest to test naukowy. To demonstracja metody -- jeden temat, dwa modele, dwa różne prompty, porównanie wyników.

Autor: [Martin Sawicki](https://www.linkedin.com/in/msawicki/)

## Struktura repozytorium

```
prompty/
  01-prompt-pierwotny.md      # Pierwszy, pośpiesznie napisany prompt
  02-prompt-poprawiony.md     # Prompt zaprojektowany z Claude (narrative prompting)

raporty/
  01-Gemini-v1-SVAR-raport.pdf    # Gemini Deep Research, prompt v1
  02-Manus-v1-GOPSM-raport.pdf    # Manus, prompt v1
  03-Gemini-v2-narrative-raport.pdf  # Gemini Deep Research, prompt v2
  04-Manus-v2-narrative-raport.pdf   # Manus, prompt v2

badania/
  research-llm-forecasting-2025-2026.md  # Przegląd badań o LLM-ach jako prognostach
  porownanie-v1-vs-v2.md                 # Analiza porównawcza raportów v1 i v2
```

## Kontekst

4 marca 2026. Wojna USA/Izrael-Iran trwa od 28 lutego. Cieśnina Ormuz de facto zablokowana. Ceny hurtowe paliw w Polsce rosną.

Pytanie: czy modele językowe przewidzą ceny paliw za tydzień i za miesiąc?

## Co się wydarzyło

**Prompt v1** (napisany pospiesznie) wyprodukował dwa raporty oparte na halucynacjach:
- Manus wymyślił nieistniejący framework GOPSM (Geopolitical Oil Price Shock Model)
- Gemini napisał raport tak, jakby uruchomiło model ekonometryczny SVAR -- ale nic nie uruchomiło

**Prompt v2** (zaprojektowany z Claude na podstawie badania Phama i Cunninghama o narrative prompting) wyeliminował halucynacje frameworków i wymusił na modelach uczciwość metodologiczną.

## Prognozy do weryfikacji

### Scenariusz A: wojna kończy się za tydzień (11 marca 2026)

| Paliwo | Gemini v2 | Manus v2 |
|--------|-----------|----------|
| Pb95   | 5,85-6,05 zł/l | 6,80-7,20 zł/l |
| ON     | 6,15-6,30 zł/l | 7,50-8,00 zł/l |
| LPG    | 2,82-2,90 zł/l | 3,25-3,45 zł/l |

### Scenariusz B: wojna trwa miesiąc (4 kwietnia 2026)

| Paliwo | Gemini v2 | Manus v2 |
|--------|-----------|----------|
| Pb95   | 7,10-7,40 zł/l | 7,80-8,50 zł/l |
| ON     | 7,60-8,10 zł/l | 8,50-9,50 zł/l |
| LPG    | 3,50-3,80 zł/l | 3,80-4,20 zł/l |

Weryfikacja: e-petrol.pl, 11 marca i 4 kwietnia 2026.

## Kluczowe badania

- **ForecastBench (ICLR 2025)** -- ranking LLM-ów vs superforecasterów. GPT-4.5: 0,10. Ludzie: 0,08. [forecastbench.org](https://www.forecastbench.org/)
- **Pham & Cunningham (2024)** -- narrative prompting poprawia prognozy LLM-ów. [arXiv:2404.07396](https://arxiv.org/abs/2404.07396)
- **Lookahead bias (2025)** -- żaden model nie przeszedł testu odporności na podglądanie danych treningowych. [arXiv:2512.23847](https://arxiv.org/abs/2512.23847)
- **Banque de France (2025)** -- LLM-y lepsze od ekonometrii przy szokach (COVID). [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5305389)

## Licencja

Materiały udostępnione do celów edukacyjnych i replikacji. Cytuj źródło.
