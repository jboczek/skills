# Excheck examples

Adapt the stage order, level of detail, and completion checks to the task. Derive tools, approvals, and delivery endpoints from the task and repository instructions.

**Example 1 — Coding task with test-first, unified Verify, and a PR endpoint:**

```markdown
### Excheck

- [ ] A. **Prep** — Przygotować gałąź zgodnie z konwencją repozytorium; można rozpocząć pracę.
- [ ] B. **Work — Flexible URL Handling** — Obsłużyć uzgodnione formaty adresów we wspólnej logice.
  - [ ] B1. RED — Testy dla rozszerzonych URL ujawniają brak obsługi, a zwykłe URL pozostają objęte regresją.
  - [ ] B2. Dodać wspólną normalizację adresów; wymagane interfejsy korzystają z tej samej logiki.
  - [ ] B3. GREEN — Testy nowych formatów i regresji HTTPS/SSH przechodzą.
- [ ] C. **Work — Import Flow** — Udostępnić uzgodnione komendy i interakcje; wymagane scenariusze działają zgodnie z planem.
- [ ] D. **Docs** — Uaktualnić instrukcję importu; przykłady odpowiadają uzgodnionemu zachowaniu.
- [ ] E. **Verify** — Zweryfikować kompletne rozwiązanie przed PR. Jeśli skill `verify` jest dostępny i pasuje do zadania, obejmuje oba poniższe wyniki.
  - [ ] E1. Functional Verification — Scenariusze importu dla nowych formatów i regresji HTTPS/SSH mają wynik GREEN, a dowody wskazują sprawdzoną rewizję.
  - [ ] E2. Code Review — Niezależny przegląd zgodności z planem i jakości zmian ma wynik GREEN bez uwag blokujących.
- [ ] F. **Deliver — Pull Request** — Przekazać zweryfikowaną zmianę do uzgodnionego etapu PR.
  - [ ] F1. Utworzyć PR z dowodami testów i niezależnego przeglądu.
  - [ ] F2. [Human] PR Approval — Wymagany reviewer zatwierdził PR.
```

**Example 2 — Analysis task, not a software implementation:**

```markdown
### Excheck

- [ ] A. **Work — Architecture Analysis** — Porównać uzgodnione warianty z wymaganiami i stanem systemu; ograniczenia są udokumentowane.
- [ ] B. **Verify — Findings** — Zweryfikować rezultaty analizy.
  - [ ] B1. Evidence Verification — Źródła potwierdzają wnioski, a braki danych są oznaczone; wynik GREEN.
  - [ ] B2. Independent Review — Niezależnie oceniono argumentację i rekomendację; brak nierozwiązanych zastrzeżeń blokujących, wynik GREEN.
- [ ] C. **Deliver — Recommendation** — Dostarczyć porównanie, rekomendację i otwarte decyzje w uzgodnionym miejscu.
```

**Example 3 — Actual unresolved decision or unavailable checks:**

```markdown
### Do ustalenia

- Dwa obowiązujące dokumenty opisują sprzeczne reguły wyboru źródeł. Wskazać obie reguły i wpływ na rezultat; zależna część Work czeka na rozstrzygnięcie.
- Procedura testów wizualnych nie jest dostępna. Nie można potwierdzić narzędzia ani środowiska; odpowiedni krok Verify pozostaje warunkowy, a nie GREEN.
```

**Example 4 — Preparatory refactoring before a change in behavior**

The checkout and quote flows have duplicated delivery eligibility rules. The feature adds a new restriction to both flows.

```markdown
### Excheck

- [ ] A. **Work — Delivery Rule Refactoring** — Przenieść regułę kwalifikacji dostawy do wspólnej logiki obu ścieżek.
  - [ ] A1. Utrwalić dotychczasowe wyniki kwalifikacji dla adresów obsługiwanych i odrzucanych w obu ścieżkach.
  - [ ] A2. Potwierdzić po refaktoryzacji, że obie ścieżki używają wspólnej reguły i nadal zwracają dotychczasowe wyniki.
- [ ] B. **Work — Delivery Restrictions** — Wprowadzić ograniczenie dostawy dla uzgodnionych typów adresów. Wycena i finalizacja zamówienia zwracają zgodne wyniki.
- [ ] C. **Verify** — Ocenić kompletne rozwiązanie.
  - [ ] C1. Functional Verification — Testy nowego ograniczenia i regresji w obu ścieżkach przechodzą. Wyniki są zapisane dla sprawdzonej rewizji.
  - [ ] C2. Code Review — Niezależny przegląd potwierdza obsługę uzgodnionych scenariuszy i brak uwag blokujących.
```
