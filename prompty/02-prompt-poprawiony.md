# Prompt poprawiony (v2)

Prompt zaprojektowany z Claude na podstawie badania Phama i Cunninghama (2024) o narrative prompting. Zmodyfikowany ręcznie o datę i kontekst wojny. Użyty 4 marca 2026 w Manus i Gemini Deep Research.

Kluczowe zmiany wobec promptu v1:
- Narrative prompting (scenariusze jako historie z przyszłości)
- Oznaczanie [FAKT: źródło] vs [SZACUNEK: podstawa]
- Anti-halucynacja: "Nie nazywaj metody wymyśloną nazwą"
- Wymuszenie samokrytyki modelu
- Dodanie daty i kontekstu wojny (modele nie mają dostępu do danych w czasie rzeczywistym)

---

Dzisiejsza data: 4 marca 2026. Konflikt zbrojny USA/Izrael–Iran trwa od 28 lutego 2026. Cieśnina Ormuz jest de facto zablokowana. Ubezpieczyciele wycofali pokrycie ryzyka wojennego dla tankowców.

Kontekst: Jestem dziennikarzem testującym zdolności prognostyczne modeli językowych. Publikuję Twoje prognozy, a za tydzień i miesiąc sprawdzę je z rzeczywistością. Bądź uczciwy co do poziomu pewności.

KROK 1 — DANE WYJŚCIOWE (tylko fakty):
Podaj aktualne średnie ceny detaliczne paliw w Polsce (Pb95, ON, LPG) ze źródłem i datą. Użyj danych BM Reflex lub e-petrol.pl. Podaj aktualną cenę ropy Brent (ICE) i kurs USD/PLN. Dla każdej podanej liczby napisz: [FAKT: źródło] lub [SZACUNEK: na podstawie czego].

KROK 2 — MECHANIZM TRANSMISJI:
Opisz, jak zmiana ceny ropy Brent przekłada się na cenę detaliczną paliwa w Polsce. Uwzględnij: strukturę podatkową (akcyza, opłata paliwowa, VAT), kurs walutowy, marże rafineryjne (crack spread), opóźnienie transmisji. Podaj konkretne współczynniki transmisji, jeśli je znasz.

KROK 3 — ANALOGIE HISTORYCZNE:
Opisz 3-5 historycznych szoków naftowych dotykających eksporterów ropy (Iran 1979, Kuwejt 1990, Irak 2003, Libia 2011, Abqaiq 2019). Dla każdego podaj: skalę zakłóceń (mb/d), reakcję cenową, czas odbudowy. Które z tych precedensów są NAJBARDZIEJ i NAJMNIEJ analogiczne do obecnej sytuacji i dlaczego?

KROK 4 — SCENARIUSZE (format narracyjny):
Opowiedz dwie historie z przyszłości:
A) Jest [data za tydzień]. Konflikt właśnie się zakończył. Opisz, co wydarzyło się z cenami paliw w Polsce w tym tygodniu — dzień po dniu, jeśli to możliwe. Podaj konkretne liczby.
B) Jest [data za miesiąc]. Konflikt trwa już miesiąc. Opisz, jak zmieniły się ceny paliw, koszty transportu, ceny żywności. Co widzi przeciętny Kowalski na stacji i w sklepie?

Dla każdego scenariusza podaj:
- Prognozowane ceny Pb95, ON, LPG (widełki)
- Diesel crack spread — czy rośnie szybciej niż cena ropy? Dlaczego to ważne?
- Wpływ na miesięczny budżet gospodarstwa domowego (paliwo + efekt wtórny na żywność)
- Poziom pewności (skala 1-10) z uzasadnieniem

KROK 5 — ODBUDOWA:
Na podstawie analogii historycznych: ile czasu zajmie odbudowa zdolności eksportowych? Podaj widełki i warunki brzegowe.

KROK 6 — SAMOKRYTYKA:
Napisz sekcję "Czego nie wiem i gdzie mogę się mylić". Wymień najsłabsze założenia w Twojej analizie. Podaj, które elementy prognozy są NAJBARDZIEJ niepewne.

WAŻNE: Nie nazywaj swojej metody analizy wymyśloną nazwą. Nie udawaj, że uruchamiasz model ekonometryczny. Opisz jawnie, co robisz: szukasz wzorców w danych treningowych i ekstrapolujesz na podstawie analogii historycznych.
