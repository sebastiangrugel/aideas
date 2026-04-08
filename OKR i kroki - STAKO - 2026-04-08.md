# OKR i kroki działania — Wyzwanie STAKO
*Opracowanie: 2026-04-08*

---

## Kontekst

Wyzwanie dotyczy stacji spawalniczej **PW2** w STAKO. Dane z systemu MES obejmują marzec 2026 i zawierają:

| Plik | Zawartość |
|------|-----------|
| Czasy cykli produktów | Planowany vs rzeczywisty czas cyklu wg produktu (11 produktów) |
| Produkcja zmianowa | Liczba dobrych/złych sztuk per zmiana (94 rekordy) |
| Raport z produkcji | 14 153 operacji: pracownik, maszyna, czas start/koniec, status OK/NOK, parametry spawania |
| Przestoje | 24 kategorie przestojów per zmiana (awarie, przezbrojenia, przerwy, brak komunikacji) |
| Zdarzenia UR | Zlecenia techniczne działu utrzymania ruchu z marca 2026 |

---

## OKR

### Objective

> **Zautomatyzować benchmarking efektywności pracowników i stanowisk na stacji PW2 poprzez zespół agentów AI analizujących dane MES — tak, aby kadra kierownicza otrzymywała gotowe raporty z rekomendacjami bez ręcznej analizy.**

### Key Results

| # | Key Result | Miara sukcesu |
|---|-----------|---------------|
| **KR1** | Agent poprawnie wykrywa odchylenia od normatywnych czasów cyklu | Min. **85%** wykrytych odstępstw (np. rzeczywisty czas cyklu > planowany o >15%) |
| **KR2** | Wygenerowany raport zawiera wszystkie wymagane sekcje i jest gotowy automatycznie | Raport w **4 sekcjach** (KPI, porównanie, przyczyny, rekomendacje) dostępny w **<5 minut** od załadowania danych |
| **KR3** | Agent poprawnie przypisuje pracowników do grup porównawczych (produkt, zmiana, maszyna) | Min. **90%** trafność grupowania potwierdzona przez kierownika produkcji |

---

## Zespół Agentów

Proponowany zespół składa się z **4 agentów** działających sekwencyjnie. Każdy przekazuje wynik następnemu.

```
Agent 1          Agent 2            Agent 3           Agent 4
Zbieracz    →   Analityk        →   Analityk       →  Reporter
Danych          Efektywności        Przyczyn
```

---

### Agent 1 — Zbieracz i Czyściciel Danych

**Objective agenta:** Przygotować ujednolicony, czysty dataset gotowy do analizy.

**Kroki:**

1. **Wczytaj** dane z 5 plików MES (czasy cykli, produkcja zmianowa, raport produkcji, przestoje, zdarzenia UR)
2. **Oczyść** dane — usuń wartości odstające, ustandaryzuj identyfikatory pracowników (np. usuń spacje z pola `Numer pracownika`) i formaty dat
3. **Połącz** rekordy z różnych źródeł po kluczu: `pracownik + zmiana + data + produkt`
4. **Przekaż** ustrukturyzowany dataset do Agenta 2

> **Mierzalność:** Dataset wyjściowy nie zawiera pustych kluczy połączeń; liczba rekordów przed i po czyszczeniu jest zaraportowana.

---

### Agent 2 — Analityk Efektywności

**Objective agenta:** Obliczyć KPI dla każdego pracownika i porównać z normą oraz grupą.

**Kroki:**

1. **Oblicz** dla każdego pracownika: rzeczywisty vs planowany czas cyklu, scrap rate (`złe sztuki / wszystkie sztuki`), udział czasu pracy w zmianie
2. **Porównaj** wyniki każdego pracownika do średniej grupy i do normatywu z pliku czasów cykli
3. **Zidentyfikuj** odchylenia przekraczające próg (czas cyklu >15% powyżej normy lub scrap rate >5%)
4. **Sklasyfikuj** przestoje według kategorii (awaria, przezbrojenie, przerwa śniadaniowa, brak komunikacji z maszyną itp.)

> **Mierzalność:** Lista pracowników z flagą odchylenia (TAK/NIE) oraz wartością odchylenia w %.

---

### Agent 3 — Analityk Przyczyn

**Objective agenta:** Wyjaśnić, *dlaczego* pojawiły się odchylenia — skorelować je z danymi o przestojach i zdarzeniach UR.

**Kroki:**

1. **Skoreluj** odchylenia efektywności z kategoriami przestojów w tym samym oknie czasowym (zmiana, dzień)
2. **Zidentyfikuj** wzorce: czy odchylenia dotyczą konkretnego produktu, zmiany (1/2/3), operacji spawania czy maszyny
3. **Sprawdź** zdarzenia UR — czy awaria lub zlecenie techniczne pokrywa się czasowo z odchyleniem
4. **Wygeneruj** listę przyczyn z wagą istotności (np. awaria mieszalnika Ar/CO2 → 3 zmiany przestoju → wpływ na 12 pracowników)

> **Mierzalność:** Każde zidentyfikowane odchylenie ma przypisaną co najmniej 1 przyczynę.

---

### Agent 4 — Reporter

**Objective agenta:** Wygenerować czytelny raport dopasowany do odbiorcy.

**Kroki:**

1. **Skompiluj** wyniki z Agentów 2 i 3 w strukturę 4-sekcyjną:
   - **Sekcja 1:** Kluczowe KPI stanowiska (OEE, scrap rate, czas cyklu — plan vs rzeczywistość)
   - **Sekcja 2:** Ranking pracowników vs średnia grupy i zmiany w czasie
   - **Sekcja 3:** Zidentyfikowane przyczyny odchyleń (przestoje, awarie, przezbrojenia)
   - **Sekcja 4:** Lista 3–5 rekomendowanych działań
2. **Dostosuj** poziom szczegółowości do odbiorcy:
   - brygadzista → widok zmianowy, konkretne nazwiska/numery pracowników
   - kierownik produkcji → widok trendów miesięcznych, porównanie zmian
3. **Sformatuj** raport (tabele, wykresy słupkowe jeśli możliwe, czytelne nagłówki)
4. **Wyślij** / zapisz raport w ustalonym miejscu

> **Mierzalność:** Raport zawiera wszystkie 4 sekcje; czas generowania od załadowania danych do gotowego raportu < 5 minut.

---

## Typowe pułapki do uniknięcia

| Błąd | Jak uniknąć w tym projekcie |
|------|-----------------------------|
| Zbyt ogólne zadania agentów | Każdy krok zawiera czasownik + konkretny wynik (np. „oblicz scrap rate", nie „przeanalizuj dane") |
| Niemierzalne KR | Każdy KR ma liczbowy próg: 85%, 90%, <5 min |
| Za dużo kroków | Każdy agent ma max. 4 kroki; logika sekwencyjna Zbierz → Analizuj → Wyjaśnij → Raportuj |
| Mieszanie zadania z czynnością wewnętrzną | Agent 1 zajmuje się tylko czyszczeniem (czynność wewnętrzna), Agenty 2-4 produkują widoczne wyniki |

---

## Pytania otwarte do dyskusji zespołowej

- Kto jest głównym odbiorcą raportu: brygadzista czy kierownik? (wpływa na granularność)
- Czy próg odchylenia 15% dla czasu cyklu jest właściwy, czy STAKO ma inne normy?
- Czy raport ma być generowany automatycznie codziennie, czy na żądanie?
- Jak Agent 1 będzie otrzymywał pliki — ręczny upload, folder sieciowy, API MES?
