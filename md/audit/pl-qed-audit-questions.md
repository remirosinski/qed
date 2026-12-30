# Audyt z QED

Siatka audytu, która następuje, przepuszcza projekt cyfrowy przez sito 8+1 Praw. Każde Prawo stawia w niej kilka pytań diagnostycznych i proponuje swoje dźwignie, kierunki działania, a nie ustawienia panelu sterowania. 2 sposoby użycia, zależnie od czasu, jakim dysponujesz: przeczytanie samych pytań, które wystarcza, by wydobyć na jaw to, na co nikt nie spojrzał, oraz ocena od 0 do 5 dla każdego Prawa, która daje profil projektu i pozwala porównać go z nim samym 6 miesięcy później.

Nadaje się też do użycia, którego domaga się ta książka: przekaż jej tekst asystentowi, razem z tym, co wiesz o swoim projekcie, i po tym, jak sam na nią odpowiesz, poproś go, by odpowiedział z kolei on, i zobacz, co znajdzie. Ty zachowasz decyzję, on poprowadzi listę. Zanim powierzysz mu swój projekt, usuń z niego nazwy i nazwiska: sekcja „[Zadawanie pytań tej książce z pomocą AI](https://github.com/remirosinski/qed/blob/main/md/pl-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)” mówi, co zatrzymać u siebie.

## Prawo 0: najpierw intencja
*Wszystko zaczyna się od intencji, zanim powstanie jakikolwiek ekran. Zaufanie projektuje się od samego początku.*

Pytania
- Czy intencja jest zapisana przed pierwszą makietą?
- Czy wiadomo, dlaczego produkt istnieje i dla kogo, zanim wybierze się rozwiązanie?
- Czy zaufanie jest projektowane od samego początku?

Dźwignie
- Sformułować intencję i problem przed jakimkolwiek interfejsem.
- Odróżniać to, co wiadomo, od tego, co się zakłada.

## Prawo 1: treść i forma, razem
*Treść i forma są nierozłączne. Projekt i kod także.*

Pytania
- Czy projekt i kod są przemyślane razem?
- Czy decyzja dotycząca interfejsu zna swój koszt wykonania, a wybór w kodzie swój wpływ na interfejs?
- Czy dług doświadczenia jest nazwany i wybrany?

Dźwignie
- Wspólny język projektowanie ↔ programowanie (tokeny, wspólny system).
- Decydować o długu świadomie, spłacać go w każdej iteracji.
- Sprawić, by odmowa, wypisanie się i rezygnacja były tak proste jak zgoda, zapisanie się i subskrypcja.

## Prawo 2: wpływ kontekstu
*Kontekst zmienia wszystko, co przeżywa się w interfejsie. Dobre doświadczenie się dostosowuje i pozostaje użyteczne, gdy warunki się pogarszają.*

Pytania
- Czy doświadczenie odpowiada na obserwowalny kontekst (miejsce, moment, urządzenie, sieć, kultura), a nie na przeciętnego użytkownika?
- Czy produktu nadal da się używać, gdy sieć jest wolna lub uwaga jest zajęta czymś innym?
- Czy produkt trzyma się kontekstu, który może zaobserwować, nie zgadując stanu wewnętrznego?

Dźwignie
- Projektować przypadki zdegradowane jako przypadki pierwszoplanowe.
- Opierać się na tym, co obserwowalne, a nie na kruchym wnioskowaniu.

## Prawo 3: spójność w każdej skali
*Te same wzory powtarzają się od szczegółu po system. Niektóre warstwy ewoluują szybko, inne powoli.*

Pytania
- Czy wzorce są spójne od komponentu po cały system?
- Czy wiadomo, co może zmieniać się szybko, a co musi pozostać stabilne?
- Czy lokalna zmiana respektuje cały system?

Dźwignie
- Spójność dzięki wzorom wielokrotnego użytku.
- Oddzielać warstwy szybkie od wolnych, respektować rytm każdej z nich.

## Prawo 4: dostęp dla wszystkich
*Doświadczenie jest skierowane do bardzo różnorodnych ludzi, a odtąd także do maszyn. Najpierw ludzie.*

Pytania
- Czy wiadomo, kogo ten projekt wyklucza (niepełnosprawność, kontekst, kultura)?
- Czy wyszukiwarki, asystenci i agenci mogą czytać, cytować i wykorzystywać produkt?
- Gdy działa AI, czy wiadomo, kto decyduje i kto za to odpowiada?

Dźwignie
- Najpierw uczyń produkt dostępnym dla ludzi. To, co zrobisz potem dla maszyn, im także się przysłuży.
- Architektura odpowiedzialności: odwracalność, możliwość prześledzenia, uprawnienia zależne od roli AI.

## Prawo 5: wspomnienie
*Zapamiętuje się szczyt i zakończenie. Emocja tworzy pamięć.*

Pytania
- Czy szczyt i koniec doświadczenia są zaprojektowane?
- Czy zamierzony rezonans służy użytkownikowi, nie zatrzymując go wbrew jego interesowi?
- Czy maszyna przyznaje, czego nie wie, zamiast schlebiać lub zmyślać?

Dźwignie
- Dopracowywać momenty przełomowe (onboarding, zakończenie, sukces).
- Przyznawać się do swoich ograniczeń, zostawiać miejsce na przerwy, zachęcać do zajrzenia gdzie indziej.
- Poddawać każdy zabieg perswazyjny testowi szyby: czy działałby nadal, gdyby osoba go widziała, i czy mogłaby mu wtedy się oprzeć?

## Prawo 6: ciągła adaptacja
*Żywy produkt pozostaje otwarty. Uczy się i odnawia, nigdy nie dezorientując tego, kto z niego korzysta.*

Pytania
- Czy produkt uczy się, nie dezorientując tego, kto z niego korzysta?
- Czy adaptacja podlega regułom, nad którymi zespół panuje?
- Czy użytkownik zachowuje punkty odniesienia, gdy wszystko wokół niego się zmienia?

Dźwignie
- Adaptacja zarządzana: jawne reguły, stabilne punkty odniesienia.
- Rozwijać, nie niszcząc mapy mentalnej użytkownika.

## Prawo 7: żywa sieć
*Żaden produkt nie istnieje sam. Umiar jest aktem projektowania.*

Pytania
- Czy znany jest wpływ produktu na jego ekosystem i na inne produkty?
- Czy koszt energetyczny jest przedmiotem świadomego wyboru, zwłaszcza przy przetwarzaniu agentowym?
- Czy to, co zyskuje się w cyklach pracy, jest zestawiane z energią, którą to kosztuje?

Dźwignie
- Traktować efekty sieciowe i efekty zewnętrzne jako część rezultatu.
- Jawnie rozstrzygać koszt energetyczny.

## Prawo 8: interfejs, który znika
*U szczytu swojej sztuki interfejs znika. Ale to, co niewidzialne, musi pozostać zrozumiałe i pod kontrolą.*

Pytania
- Czy to, co znika, pozostaje zrozumiałe dla użytkownika?
- Czy użytkownik zachowuje kontrolę nad tym, o czym decyduje się bez niego?
- Czy znikanie odciąża wykonanie, nie ukrywając decyzji?

Dźwignie
- Uwidaczniać to, co najważniejsze w tym, co działa za kulisami.
- Zachować kontrolę i możliwość jej odzyskania.

---

## Wykres radarowy 8+1 Praw

Ocenić Prawo to umieścić je na skali od 0 do 5, tej samej dla 8+1 Praw. Każda ocena opisuje, co zespół naprawdę robi:

- 0: nikt o tym nie pomyślał.
- 1: mówi się o tym, nic nie zostało zrobione.
- 2: jest robione, czasami.
- 3: jest robione i raz sprawdzone.
- 4: jest utrzymywane w czasie.
- 5: jest utrzymywane, mierzone, a pomiar zmienił już jakąś decyzję.

Ocena nie mówi, czy odpowiedź jest dobra. Mówi, jak daleko zespół zajął się pytaniem. Aby ocenić Prawo, weź jego 3 pytania po kolei. Dla każdego poszukaj, kto je sobie zadał, co zostało zrobione i co tego dowodzi: dokument, ekran, liczba. Następnie umieść je na skali. Prawo otrzymuje ocenę swojego najsłabszego pytania. Nie liczy się średniej: pytania z oceną 1 nie nadrabia się 2 pytaniami z oceną 5. Pytanie, które zawiera kilka pytań, otrzymuje ocenę swojej najsłabszej części. Pytanie, które nie dotyczy Twojego produktu, się skreśla i nie liczy.

**Przykład: Prawo 0 portalu rezerwacji sal** (przykład z radaru i ze strony decyzji). Czy intencja jest zapisana przed pierwszą makietą? Tak, datowana notatka ramowa, czytana przy każdej wersji: jest utrzymywane w czasie, 4. Czy wiadomo, dlaczego produkt istnieje i dla kogo, zanim wybierze się rozwiązanie? Skargi w recepcji liczy się co miesiąc, a ta liczba doprowadziła już do porzucenia jednej funkcji: 5. Czy zaufanie jest projektowane od samego początku? Przechowywane dane są wypisane od początku, a lista jest przeglądana przy każdej wersji: 4. Prawo 0 ma więc ocenę 4, ocenę swojego najsłabszego pytania. Przenosi się ją na oś Prawa 0 radaru.

Drugi przykład: Prawo 4 tego samego portalu. Czy wiadomo, kogo portal wyklucza? Rezerwacja z klawiatury się nie powiodła, mówi się o tym, nic nie poprawiono, więc 1. Czy asystenci mogą odczytać portal? Znaczniki są czyste, raz sprawdzone, więc 3. Żadna AI nie działa w portalu, więc trzecie pytanie się skreśla. Prawo 4 ma ocenę 1.

Ostatnia reguła utrzymuje uczciwość skali. To, co zakładasz, nie mogąc tego pokazać, pozostaje założeniem, i na tym ocena się zatrzymuje. Ocena bez obserwacji nie przekracza 2.

**Robisz audyt z zewnątrz?** To, co możesz sam zrobić i zobaczyć w aplikacji, liczy się jako obserwacja: udany lub nieudany gest, zmierzony czas oczekiwania, zrzut ekranu. To, co wymaga zespołu, pozostaje założone i nie przekracza 2. Radar mówi wtedy, czego doświadcza użytkownik, a nie, czego chciał zespół. 9 kroków z „[Audyt bez zespołu (z zewnątrz)](https://github.com/remirosinski/qed/blob/main/md/pl-quantum-expansive-design-qed.md#audyt-bez-zespołu-z-zewnątrz)” daje jedną próbę na Prawo i sposób odczytania skali bez zespołu.

Następnie przenieś 9 ocen. Na radarze każde Prawo ma swoją oś: zaznacz ocenę na osi, a potem połącz 9 punktów. Kształt rysuje sygnaturę projektu, a wgłębienia pokazują, gdzie działać najpierw. Jeśli AI otworzyła projekt i oceniła go ze swojej strony, narysuj jej linię innym kolorem: rozbieżność o 2 punkty lub więcej trzeba omówić, a dopóki nikt tego nie sprawdził, przyjmuje się niższą z 2 ocen. Jeśli miała tylko Twój opis, zachowaj jej zastrzeżenia, nie jej linię. W przykładzie na stronach do wydruku AI jest agentem, który otworzył kod i ekrany portalu.

Radar nie jest oceną ogólną: 2 projekty o zbliżonej sumie mogą mieć przeciwstawne mocne i słabe strony. Czyta się wgłębienia, a nie średnią. Celowanie w 5 wszędzie nie jest celem. Produkt wybiera Prawa, które się dla niego liczą, zależnie od swoich odbiorców, kosztów, terminów czy regulacji: narzędzie wewnętrzne używane przez 10 ekspertów nie ma wymagań usługi publicznej. Liczy się to, by wiedzieć, dlaczego ocena pozostaje niska, i by był to świadomy wybór. Innych skal z tej książki nie należy mylić z tą. Dźwignie panelu sterowania, tak jak Twoja praktyka AI agentowej, plasują się na nazwanym poziomie: klasyfikuje się je, a nie ocenia. Indeks Cnoty, w skali do 100, jest wskaźnikiem, który się mierzy, a nie ustawieniem.

### **Ta książka we wszystkich formatach**

To polskie wydanie jest dostępne bezpłatnie, zarówno dla ludzi, jak i dla ich asystentów. Najlżejszy jest Markdown. Oto 3 formaty:

* **PDF** (18 MB): https://github.com/remirosinski/qed/blob/main/pdf/pl-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/pl-quantum-expansive-design-qed.epub

* **Markdown** (0,7 MB), do czytania i odpytywania przez AI: https://github.com/remirosinski/qed/blob/main/md/pl-quantum-expansive-design-qed.md

Kwantowe odniesienie książki: **UFE-R-202612292005-QED**

To numer tej wersji: skrót nazwy równania z książki, data i godzina, a potem skrót nazwy metody.
