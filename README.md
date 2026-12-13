# Step Back for Microsoft Copilot | Krok wstecz

**PL:** Polska adaptacja metody *Step Back* dla agentów tworzonych w **Microsoft 365 Copilot Agent Builder**. Pomaga zatrzymać spiralę kolejnych poprawek, zakwestionować błędne założenia i znaleźć prostsze rozwiązanie.

**EN:** A Polish-language adaptation of the *Step Back* method for agents built with **Microsoft 365 Copilot Agent Builder**. It helps agents recognize repetitive fixes, challenge flawed assumptions, and recommend simpler approaches.

> **Nieoficjalny projekt społecznościowy / Unofficial community project.** Nie jest produktem Microsoft ani oficjalnym wydaniem oryginalnego projektu.

## 🇵🇱 Polski

### Kiedy używać?

- Kolejne poprawki nie rozwiązują problemu, a liczba wyjątków i obejść rośnie.
- Agent proponuje następny walidator lub kontroler zamiast sprawdzić podstawowe założenia.
- Dwa modele oceniają wzajemnie swoje odpowiedzi bez wiarygodnego punktu odniesienia.
- Zespół mówi: „kręcimy się w kółko”, „potrzebujemy kroku wstecz”.

**Nie używaj** przy pierwszym błędzie, zwykłej poprawce ani wtedy, gdy każda iteracja wyraźnie poprawia wynik.

### Co robi skill?

1. Rozpoznaje sygnały utknięcia i określa tryb: OK, UWAGA, ALARM lub ESKALACJA.
2. Analizuje dostępne rzeczywiste wyniki i historię prób, bez wymyślania brakujących danych.
3. Rozróżnia problemy wyniku, mechanizmu kontroli i sposobu pomiaru.
4. Rozważa usunięcie zbędnego kroku, zmianę wyniku, kontrolę u źródła lub decyzję człowieka, zanim zaproponuje kolejny kontroler.
5. Zwraca jedną zwięzłą **kartę decyzji** z rekomendacją, kontrargumentem i mierzalnym następnym krokiem.

### Instalacja w Microsoft 365 Copilot Agent Builder

1. Pobierz plik [`skill.zip`](skill.zip) z tego repozytorium (na stronie pliku wybierz **Download raw file**).
2. Otwórz agenta w **Microsoft 365 Copilot → Agents & Skills → Agent Builder**.
3. W konfiguracji agenta przejdź do **Skills** i dodaj paczkę ZIP.
4. Zapisz lub zaktualizuj agenta i przetestuj działanie na rzeczywistym przypadku powtarzających się poprawek.

Paczka instalacyjna powinna zawierać **jeden** plik `SKILL.md`. Nie przesyłaj archiwum całego repozytorium zamiast `skill.zip`.

### Przykładowe polecenia

- „Od trzech iteracji poprawiamy ten sam przepływ i ciągle pojawiają się nowe wyjątki. Zrób krok wstecz.”
- „Sprawdź, czy naprawdę potrzebujemy kolejnego walidatora, czy problem leży w samym procesie.”
- „Przygotuj kartę decyzji: usuń krok, zmień wynik czy popraw kontroler?”

### Zawartość repozytorium

- [`skill.zip`](skill.zip) — paczka do importu do Agent Builder.
- [`SKILL.md`](SKILL.md) — czytelna wersja instrukcji (jeśli została dodana osobno).
- `README.md` — opis, instalacja i przykłady.
- `LICENSE` — informacje licencyjne.

### Różnice względem oryginału

Ta adaptacja jest przeznaczona do pracy wewnątrz Microsoft Copilot. Nie wymaga instalacji Claude Code, Codex ani integracji z marketplace.

Automatyczne wykrywanie sygnałów przez oryginalny skrypt `signals.py` zostało zastąpione oceną na podstawie danych dostępnych agentowi.

**Nie jest to funkcjonalnie identyczne z uruchomieniem oryginalnych skryptów**.

Skill nie uruchamia niezależnego modelu ani narzędzi, których agent nie ma.

---

## 🇬🇧 English

### When to use

- Repeated attempts do not improve the outcome and new exceptions or workarounds keep accumulating.
- An agent keeps suggesting validators instead of questioning the underlying workflow.
- Models judge each other without a human-verified reference.
- A team recognizes that it is going in circles.

**Do not use** for a first failure, a routine bug fix, or a process that is clearly converging.

### What the skill does

1. Identifies stagnation signals and classifies them as OK, WARNING, ALARM, or ESCALATION.
2. Reviews actual outputs and prior attempts, explicitly marking missing evidence.
3. Separates output defects, controller defects, and measurement defects.
4. Evaluates removing a step, changing the output contract, fixing the source, or involving a human before adding another controller.
5. Produces a concise **decision card** with one recommendation, counterargument, and measurable next action.

### Install in Microsoft 365 Copilot Agent Builder

1. Download [`skill.zip`](skill.zip) from this repository using **Download raw file**.
2. Open your agent in **Microsoft 365 Copilot → Agents & Skills → Agent Builder**.
3. In the agent configuration, open **Skills** and upload the ZIP package.
4. Save or update the agent and test it with a real repeated-fix scenario.

The installable package contains **one** `SKILL.md`.

Upload `skill.zip`, not a ZIP of the entire GitHub repository.

### Example prompts

- “We have tried to fix this workflow three times and keep adding exceptions. Take a step back.”
- “Do we need another validator, or is the process itself flawed?”
- “Produce a decision card comparing removal, redesign, and further validation.”

### Adaptation notes

This is a Copilot-focused adaptation, not a drop-in implementation of the original Claude Code/Codex tooling.

It does not execute the original `signals.py` detector, invoke a second model, or claim independent verification unless those capabilities are actually available.

Its decision workflow is implemented as instructions for the agent.

---

## Attribution / Autorstwo

Adapted from **[witczakm/step-back](https://github.com/witczakm/step-back)**.

Credit for the original project and its methodology belongsis an independent adaptation for Microsoft 365 Copilot.

**Licensing:**

The source project is distributed under the MIT license.

Preserve the original copyright and permission notice in the derivative distribution, alongside any applicable notices for new contributions.

Before publishing a final release, verify that this repository's `LICENSE` includes the required original notice; selecting a new MIT license template alone may not be sufficient.

## Disclaimer

The skill provides analysis and recommendations, not guaranteed correctness.

Verify important decisions against actual evidence and retain human oversight.

Features and availability of Microsoft 365 Copilot Agent Builder may vary by tenant and license.
