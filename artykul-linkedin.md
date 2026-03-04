## Czy model językowy może wygenerować trafną prognozę, ile będzie kosztować w Polsce paliwo za tydzień albo za miesiąc? Sprawdzam.

Z powodu wojny w Iranie wraca temat cen paliw. Od 28 lutego de facto zablokowana jest Cieśnina Ormuz a przez nią przepływa ok. 20% światowego handlu ropą. Ubezpieczyciele wycofali pokrycie ryzyka wojennego dla tankowców. Ceny hurtowe w Polsce już poszły w górę.

Nota na marginesie: gdyby ten konflikt zaczął się jesienią, byłoby gorzej - sezon grzewczy, wyższy popyt na diesla i gaz. To zapewne nie jest przypadek.

Pytanie, które mnie zainteresowało: czy systemy AI typu Deep Research, w tym wypadku Gemini i Manus są w stanie "przewidzieć", ile w Polsce będzie kosztować paliwo za tydzień albo za miesiąc?

Sprawdźmy.

## Kontekst: modele językowe do prognozowania

Kilka słów o tym, co wiemy o zdolnościach prognostycznych modeli językowych.

Istnieje ranking o nazwie ForecastBench (opublikowany na konferencji ICLR 2025). Działa tak: codziennie stawia pytania w stylu „czy X wydarzy się przed datą Y?" i porównuje odpowiedzi modeli językowych z odpowiedziami superforecasterów. Superprogności to ludzie, którzy w turniejach prognostycznych (organizowanych m in. przez IARPA, agencję wywiadowczą USA) konsekwentnie biją ekspertów branżowych i naukę w trafności przewidywań.

Jak wypada AI? Na skali, gdzie 0 to idealne trafienie, a 1 to kompletna pomyłka (0,25 to poziom rzutu monetą), superforecasterzy osiągają 0,08. GPT-4.5 miał skuteczność 0,10. Różnica jest niewielka i się zmniejsza. Autorzy benchmarku prognozują zrównanie pod koniec 2026.

Bank Francji porównał ChatGPT, Gemini i Claude ze swoimi modelami ekonometrycznymi w prognozowaniu PKB. W normalnych warunkach ekonometria wygrywała. Ale przy szokach, gdzie ma odniesienia i danych nie jest wiele lub są inne rodzaju modele językowe reagowały szybciej i trafniej. Tak było z COVID-em. Wojna w Iranie to też szok.

Inne badanie z 2025 wykazało, że modele językowe generują prognozy inflacji porównywalne z ankietą profesjonalnych prognostów, na której banki centralne (EBC, Fed) budują swoją politykę pieniężną. Skąd ta trafność? Modele w trakcie treningu przeczytały miliony artykułów ekonomicznych, komunikatów banków centralnych, komentarzy analityków. Wyłapują wzorce w języku, czyli odczytują jastrzębi ton szefa Fed, wzmianki o zakłóceniach łańcuchów dostaw, nagłówki o cenach żywności. Potem przekładają te sygnały na prognozy liczbowe. Czyli podstawą nie jest ekonometria. Działa rozpoznawanie wzorców w języku.

Jest poważna słabość. Modele trenowane są na danych z przeszłości i ich trafność koreluje z tym, co dostały podczas treningu. Badanie z końca 2025 wykazało, że żaden z testowanych modeli nie przeszedł testu odporności na „podglądanie" historycznych danych. Gdy pytasz o przyszłość, której w danych treningowych nie ma, to nie wiesz, ile z odpowiedzi to analiza, a ile powtórzenie znanych wzorców.

## Mój pierwszy prompt, który nie zadziałał

Oto jego treść:

> „Ustal aktualne średnie ceny paliwa w detalu w Polsce. Wybierz właściwy indeks i miarę. Następnie wybierz framework analityczny do przewidywania cen paliwa w następnych dniach, tygodniach i miesiącach. Przyjmijmy, że wojna w Iranie potrwa jeszcze tydzień. Potem przyjmijmy, że potrwa jeszcze miesiąc. Potem ustal, w jakim czasie państwa dotknięte wojną z Iranem odbudują swoje zdolności eksportowe. Weź pod uwagę inne konflikty w przeszłości, które dotknęły państwa takie jak Iran — eksporterów ropy i gazu. Wyjaśnij rozumowanie i zaprezentuj przewidywania."

Zbyt pospiesznie napisałem prompt. Wpisany do Manus i do Gemini wyprodukował dwa raporty, które wyglądały profesjonalnie, ale oparte były na halucynacjach.

Manus wymyślił framework analityczny o nazwie GOPSM (Geopolitical Oil Price Shock Model). Brzmi jak coś z podręcznika ekonomii. Nie istnieje. Żadna praca naukowa nie opisuje takiego modelu. Poprosiłem o „wybór frameworku" i model wygenerował coś, co WYGLĄDA jak nazwa z podręcznika. Klasyczna halucynacja: odpowiedź brzmi wiarygodnie, ale jest zmyślona.

Gemini chyba poszedł dalej. Napisał raport, który czyta się jak efekty z profesjonalnego oprogramowania ekonometrycznego. Opisał model SVAR (Structural Vector Autoregression), podał parametry i wyniki. Gdzie problem? Nie uruchomił żadnego modelu. Nie ma takiej możliwości. To model językowy, generuje tekst, kod, nie obliczenia. Napisał akademicki cosplay.

Prognozy obu modeli były dramatycznie rozbieżne. Benzyna Pb95 w scenariuszu „wojna trwa miesiąc": Gemini — 5,95–6,10 zł/l. Manus — 7,20–7,60 zł/l. Ponad złotówka różnicy na litrze. To samo pytanie, ten sam moment.

## Jak poprawiłem prompta? Metodologia pracy.

Claude wyszukał dla mnie badania naukowe o próbach używania modeli językowych do prognozowania. Między innymi pracę Phama i Cunninghama (2024), którzy opisują technikę „narrative prompting". Zamiast po prostu pytać model wprost „jaka będzie cena ropy?", prosisz go o opowiedzenie historii z przyszłości: „Jest 11 marca 2026. Tydzień temu wybuchł konflikt. Opisz, co się wydarzyło dzień po dniu." Badanie wykazało, że taki format wymusza na modelu konkretność i redukuje ogólnikowe wymijanie.

Na tej podstawie Claude zaproponował poprawiony prompt, 6-krokowy: dane wyjściowe (tylko fakty) → mechanizm transmisji cen → analogie historyczne → scenariusze w formacie narracyjnym → odbudowa zdolności eksportowych → samokrytyka modelu.

Kluczowe zmiany wobec mojego pierwszego prompta:

Każda liczba musi być oznaczona [FAKT: źródło] lub [SZACUNEK: podstawa]. I jedna instrukcja, która okazała się najważniejsza: „Nie nazywaj swojej metody analizy wymyśloną nazwą. Nie udawaj, że uruchamiasz model ekonometryczny. Opisz jawnie, co robisz."

Ja lekko zmodyfikowałem prompt od Claude: dodałem dzisiejszą datę (4 marca 2026) i kontekst wojny (konflikt od 28 lutego, blokada Ormuz, wycofanie ubezpieczeń). Modele mają datę z materiału treningowego i zbyt często używają jej domyślnie. Nauczyłem się, że warto im powiedzieć, w jakim świecie się znajdują.

Pełna treść obu promptów na GitHubie (link na końcu).

## Co nowy prompt zmienił w wynikach?

Modele przestały tak wyraźnie halucynować. Żadnych wymyślonych frameworków (mam nadzieję - pewność miałbym, gdyby był ekspertem). Manus zaczął od disclaimera: „Niniejszy raport jest wynikiem analizy opartej na poszukiwaniu wzorców w danych treningowych. Autor nie uruchamia modelu ekonometrycznego." A w sekcji samokrytyki: „Jestem modelem językowym."

Modele podały wyższe ceny paliw niż w pierwszej rundzie. Szczególnie Gemini, które wcześniej było bardziej optymistyczne, teraz podniosło prognozy.

Scenariusz A, czyli wojna kończy się za tydzień (prognoza na 11 marca 2026):

Benzyna Pb95: Gemini prognozuje 5,85–6,05 zł/l, Manus: 6,80–7,20 zł/l. Diesel (ON): Gemini 6,15–6,30 zł/l, Manus: 7,50–8,00 zł/l. LPG: Gemini 2,82–2,90 zł/l, Manus: 3,25–3,45 zł/l.

Wpływ na budżet domowy: od prawie nieodczuwalnego (Gemini: +15–30 zł/miesiąc) do wyraźnego (Manus: +150–250 zł/miesiąc).

Scenariusz B, gdzie wojna trwa miesiąc (prognoza na 4 kwietnia 2026):

Benzyna Pb95: Gemini 7,10–7,40 zł/l, Manus: 7,80–8,50 zł/l. Diesel (ON): Gemini 7,60–8,10 zł/l, Manus: 8,50–9,50 zł/l. LPG: Gemini 3,50–3,80 zł/l, Manus: 3,80–4,20 zł/l.

Wpływ na budżet 4-osobowej rodziny: Gemini szacuje +430–550 zł/miesiąc, Manus +400–650 zł/miesiąc. Nie tylko tankowanie — transport drożeje, więc żywność, usługi, ogrzewanie idą w górę.

Oba modele zgodne w jednym: diesel drożeje szybciej niż benzyna. Marża rafineryjna na dieslu rośnie gwałtowniej, bo transport towarowy jest mniej elastyczny w tym aspekcie. Kierowca patrzy na cenę Pb95 na stacji, ale to cena diesla napędza inflację żywności.

Rozbieżność między modelami? Nadal jest: od 40 groszy do złotówki na litrze. Identyczny prompt, te same dane wejściowe, różne odpowiedzi.

## Wracam za tydzień

Sprawdzę realne ceny paliw na e-petrol.pl 11 marca i 4 kwietnia i porównam z prognozami. Jeśli już to spodziewam się porażki modeli. W końcu nie do tego służą. Jeśli im się uda, to będzie ciekawe.

Jak napisał sam Manus w sekcji samokrytyki: „Nie modeluję zachowań ludzkich i politycznych, a asymetria informacji jest poza zasięgiem mojej metody." Ewentualny sukces modeli może być przypadkowy. Dopiero powtórzenie tego odpowiednią liczbę razy pokazałoby, czy statystycznie modelom to się udaje.

Obyśmy w rzeczywistości nie mieli aż tylu okazji.

---

Prompty, raporty i badania naukowe na GitHubie:

https://github.com/martinmajsawicki/forecasting-with-llm-deep-research
