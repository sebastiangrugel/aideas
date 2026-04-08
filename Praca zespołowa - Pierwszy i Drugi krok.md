# Praca zespołowa — Moduł 1

---

## Część 1: Pierwszy krok — OKR dla Agentów AI

### Co to jest OKR?

**OKR** — metoda definiowania celów stosowana m.in. przez Google i Intel.

Pomaga ustalić:

- **Objective** — co chcemy osiągnąć
- **Key Results** — jak to zmierzymy

> OKR – czyli Objectives (cele) oraz Key Results (kluczowe rezultaty)

Dzięki temu mamy jasność w dwóch kwestiach:

1. Co chcemy osiągnąć
2. Jak sprawdzimy, czy nam się to udało

---

### Dlaczego warto stosować OKR przy projektowaniu Agentów AI?

- Skupia nas na efekcie, nie technologii
- Ułatwia testowanie i ocenę działania
- Daje jasny punkt odniesienia dla zespołu

---

### Objective — ogólny cel Agenta

**Objective = kierunek działania Agenta**

Przykłady:

- „Zautomatyzowanie i przygotowanie raportów tygodniowych"
- „Wspieranie audytu czystości salonów sprzedaży"
- „Oszczędzanie czasu zespołu o 80%"

---

### Key Results — konkretne efekty działania Agenta

> „Skąd będziemy wiedzieć, że nasz Agent spełnia swoją rolę?"

**Key Results = jak zmierzymy sukces?**

Przykłady:

- „Czas przygotowania raportu skrócony z 3 godzin do 20 minut."
- „Dokładność audytu wzrosła o 30%."
- „90% dokumentów trafia do zarządu bez poprawek."

---

### Przykładowe OKR dla trzech typów Agentów

| Agent | Objective | Key Results |
|-------|-----------|-------------|
| **Analityk marketingowy** | Zautomatyzować analizę raportów kwartalnych | KR1: Czas przygotowania zestawienia skrócony z 2h do 30 min<br>KR2: 90% zgodności z analizą manualną<br>KR3: Raport gotowy w 3 krokach |
| **Asystent formalny** | Wspomóc przygotowanie dokumentów zarządczych | KR1: 90% dokumentów zaakceptowanych bez poprawek<br>KR2: Skrócenie przygotowania dokumentu z 1h do 20 min |

---

### Typowe błędy przy tworzeniu OKR

1. **Zbyt ogólny cel** — np. „Ułatwić pracę działu." — to nic nie mówi o tym, jak i komu.
2. **Niemierzalne Key Results** — np. „Zwiększyć jakość."
3. **Zbyt dużo Key Results** — pamiętaj: lepiej 2–3 konkretne, niż 7 ogólników.

---

### Zadanie

> Zapisz swój Objective oraz Key Results dla Agenta, którego projektujesz.

---

## Część 2: Drugi krok — Projektowanie kroków działania Agenta

> Przy budowaniu i testowaniu proof of concept chodzi o to, żeby stworzyć efektywny, działający model – a to łatwiej osiągnąć, kiedy mamy ograniczoną liczbę kroków.

### Dlaczego kilka kroków?

- Prostota > rozbudowanie
- Większa efektywność przy mniejszej liczbie kroków
- Łatwiejsze debugowanie i testowanie

---

### Zasady projektowania listy kroków

#### Zasada 1: Każdy krok musi mieć czasownik działania

Każdy krok powinien opisywać czynność, którą Agent ma wykonać. Dzięki temu łatwo będzie określić, co dokładnie Agent robi i jak sprawdzić, czy wykonał to poprawnie.

Przykłady:
- „zbierz dane"
- „porównaj raporty"
- „napisz streszczenie"

#### Zasada 2: Zadania mogą być od siebie zależne

Często zadania muszą być wykonane po sobie. Jeśli zadania są ze sobą powiązane, powinniśmy myśleć o budowaniu zespołu Agentów.

Przykład:
1. najpierw Agent zbiera dane
2. potem kolejny Agent je analizuje
3. a na końcu trzeci rekomenduje działania

#### Zasada 3: Każde zadanie musi być mierzalne

Mierzalność oznacza, że łatwo możemy określić, czy Agent wykonał zadanie poprawnie. Jeśli zadanie jest zbyt ogólne (np. „sporządź raport"), nie będziemy wiedzieli, jak zmierzyć efektywność Agenta.

#### Zasada 4: Kolejność działań musi być logiczna i przewidywalna

Jeśli zadania są chaotyczne, Agent może się pogubić. Musimy zadbać, aby kolejność działań była przejrzysta i jasno określona.

Przykład: **Zbierz → Przeanalizuj → Zarekomenduj**

---

### Czym różni się „zadanie" od „czynności wewnętrznej"?

**Zadanie** = co użytkownik widzi i co Agent wykonuje na zewnątrz. To jest widoczna akcja, jak „porównanie danych", „tworzenie raportu" — coś, co daje efekt, który użytkownik od razu dostrzega.

**Czynność wewnętrzna** = operacja, która dzieje się w tle, np. Agent może potrzebować wczytać plik, przetworzyć dane czy uporządkować informacje.

---

### Precyzja kroków — przykład

Cel: stworzenie rekomendacji marketingowych na podstawie raportów trendowych.

**Agent 1 — precyzyjnie określone kroki:**

1. „Zbierz dane z raportów trendowych X oraz Y" *(tutaj podajesz konkretne tytuły)*
2. „Porównaj dane z obu raportów — wyciągnij konkretne informacje, a następnie uporządkuj je w hierarchii od najważniejszej do najmniej ważnej"
3. „Zidentyfikuj kluczowe odchylenia w wynikach."
4. „Na podstawie wyników zaproponuj 3 rekomendacje marketingowe."

**Agent 2 — ogólne kryteria działania:**

1. „Zbierz dane z raportów trendowych."
2. „Porównaj dane z dostępnych raportów."
3. „Zidentyfikuj najważniejsze wnioski z raportu."
4. „Przygotuj rekomendacje marketingowe."

> Twoim zadaniem jest właśnie podczas eksperymentowania odkryć, gdzie trzeba być bardziej precyzyjnym, a gdzie zostawić Agentom swobodę działania.

---

### Schematy dla najczęstszych zastosowań Agentów

**Analityk danych** *(przetworzenie raportów i przedstawienie wyników)*

1. Zbierz dane z raportów marketingowych.
2. Porównaj dane z poprzednim miesiącem.
3. Znajdź odchylenia i anomalie.
4. Zarekomenduj działania na podstawie wyników.

**Audytor zdjęć** *(sprawdzanie materiałów wizualnych)*

1. Wczytaj zdjęcia z salonu.
2. Przeanalizuj zdjęcia pod kątem niezgodności.
3. Zidentyfikuj braki i niezgodności.
4. Wygeneruj raport.

**Asystent formalny** *(wspomaganie przygotowania dokumentów)*

1. Zbierz dane do raportu.
2. Sprawdź kompletność informacji.
3. Sformatuj dokument.
4. Prześlij draft do zarządu.

---

### Typowe błędy przy definiowaniu zadań

1. **Zbyt ogólne zadania** — np. „przygotuj analizę". Takie zadanie jest nieprecyzyjne i trudno ocenić, kiedy jest gotowe.
2. **Zbyt szczegółowe zadania** — np. „otwórz Excela, kliknij w zakładkę, wybierz filtr…". Przekształcamy Agenta w komputer, który musi wykonywać dokładne czynności, zamiast rozwiązywać problem.
3. **Zbyt duża liczba kroków** — jeśli dany Agent ma za dużo kroków do realizacji lub zespół Agentów składa się z kilkunastu elementów, całość może się pogubić i stracić skuteczność. Ograniczenie do kilku kroków dla Agenta / kilku Agentów w jednej automatyzacji to klucz do sukcesu.

---

### Podsumowanie

Każde zadanie (krok), które definiujesz, jest bezpośrednio powiązane z rolą Agenta i jego zasadami działania.

Takie podejście pozwala na większą elastyczność w projektowaniu Agentów, zwłaszcza gdy mamy do czynienia z bardziej złożonymi zadaniami, które wymagają współpracy kilku różnych funkcji.
