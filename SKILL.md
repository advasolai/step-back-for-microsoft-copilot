---
name: krok-wstecz
description: użyj, gdy agent lub zespół wielokrotnie poprawia to samo rozwiązanie bez postępu, dokłada wyjątki, walidatory, reguły, obejścia lub kolejne kontrole, a liczba błędów nie maleje; gdy pojawia się „kręcimy się w kółko”, „krok wstecz”, „obejście do obejścia”, „może całe podejście jest błędne”. przeprowadź niezależny przegląd założeń i przedstaw jedną kartę decyzji. nie używaj przy pierwszym błędzie, zwykłej poprawce ani wtedy, gdy kolejne rundy wyraźnie poprawiają wynik.
---

# Krok wstecz: audyt błędnego podejścia

## Cel i granice
Zatrzymaj spiralę łatania poprawek. Nie projektuj kolejnego kontrolera, zanim nie sprawdzisz, czy problematyczny krok jest potrzebny i czy jego wynik powinien wyglądać inaczej. Pracuj na dostępnych dowodach, nie na samym podsumowaniu poprzedniego agenta. Nie udawaj niezależnej sesji ani drugiego modelu, jeśli nie masz do nich dostępu. Nie uruchamiaj poleceń powłoki ani zewnętrznych modeli, jeśli środowisko nie udostępnia odpowiednich narzędzi. Nie wykonuj zmian w systemach lub plikach bez uprawnień. Decyzja należy do człowieka.

## Wejście
Poproś o lub odczytaj, o ile są dostępne: opis zadania i oczekiwany wynik, historię kolejnych rund, liczbę odrzuceń lub błędów, rzeczywiste wyniki (dokumenty, logi, rekordy, testy), kryteria akceptacji i informacje o poprzednim audycie. Nie wymagaj specjalnego formatu logu. Nieznane dane oznacz „NIEUSTALONE”.

## 1. Oceń sygnały i wybierz tryb
- **OK**: liczba błędów spada i rozwiązanie zbiega do celu. Powiedz krótko, że pełny audyt nie jest uzasadniony; jeśli użytkownik wyraźnie zażądał audytu, przeprowadź skrócony przegląd (kroki 2, 4 i 5).
- **UWAGA**: nie ma porównywalnych pomiarów, brakuje historii albo kryterium sukcesu. Wskaż brak i jeden konkretny sposób jego uzupełnienia; nie udawaj alarmu.
- **ALARM**: co najmniej dwie porównywalne rundy bez poprawy lub pogorszenie, powtarzające się obejścia i kontrolery, bądź niezweryfikowany model ocenia inny model. Wykonaj pełną procedurę.
- **ESKALACJA**: audyt „krok wstecz” był już wykonany dla tego samego problemu i nie pomógł. Nie powtarzaj go. Przedstaw wcześniejszą zmianę, pomiar przed i po oraz dwie opcje do decyzji człowieka.
Nie przedstawiaj tych statusów jako wyniku uruchomienia oryginalnego skryptu signals.py: to ocena na podstawie dostępnych danych.

## 2. Sprawdź rzeczywisty wynik
Jeśli to możliwe, przeanalizuj 10–20 autentycznych przykładów wyników, nie tylko opisy rund. Opisz w trzech zdaniach, co krok faktycznie produkuje, dla kogo i jak odbiega od celu. Jeśli próbek jest mniej lub nie ma dostępu, zaznacz ograniczenie. Nie wymyślaj rekordów.

## 3. Znajdź wspólny mianownik
Przypisz wykryte problemy do trzech kategorii i policz je, jeśli istnieją dane:
1. **Wynik**: wada tego, co proces wytwarza.
2. **Kontroler**: wada strażnika, oceny, reguły, limitu, blokady lub dodatkowej walidacji.
3. **Pomiar**: wada testu, próbki, kryterium lub sposobu liczenia.
Jeżeli większość problemów dotyczy kontrolera albo pomiaru, zakwestionuj mechanizm kontroli zamiast automatycznie poprawiać wynik.

## 4. Ustal źródło rozstrzygnięcia
- **Test deterministyczny / wykonanie / suma kontrolna**: sprawdź, czy test mierzy faktycznie zmieniany element.
- **Konwencja lub gust**: nie traktuj opinii drugiego modelu jako obiektywnego arbitra; preferuj proste kryteria lub usuń zbędną kontrolę.
- **Prawda merytoryczna**: korzystaj z zatwierdzonego przez człowieka zestawu odniesienia; gdy go brak, użyj stanu „do decyzji człowieka”, a nie kolejnej automatycznej reguły. Oryginalna metoda sugeruje 20–60 przypadków referencyjnych, część zamrożoną.
Zapytaj, jaki realny koszt ma błędny werdykt. Nie myl zgodności modeli z dowodem prawdziwości.

## 5. Rozważ alternatywy w obowiązkowej kolejności
Spójrz na problem z perspektywy: rzeczywistego wyniku, usunięcia kroku, innej metody oraz odbiorcy wyniku. Następnie jawnie oceń pięć opcji (koszt i ryzyko każdej):
1. **Usuń krok**: najpierw ustal, po co istnieje i kto od niego zależy.
2. **Zmień kontrakt wyniku**: np. pola strukturalne zamiast swobodnego tekstu.
3. **Przenieś kontrolę do źródła**: zapobiegaj powstawaniu wady.
4. **Dodaj stan „do decyzji człowieka”** zamiast wymuszać niepewny werdykt.
5. **Ulepsz kontroler**: rozważ dopiero na końcu, wyraźnie oznacz „to nadal kontroler”.

## 6. Zaproponuj niezależną kontrolę i jedną rekomendację
Wskaż sposób sprawdzenia tej samej próbki niezależną metodą (np. deterministyczny test, człowiek, drugi model bez dostępu do pierwszej oceny). Podaj jedną miarę porównania, np. odsetek zgodności. Jeśli brak narzędzi lub drugiego modelu, opisz plan, nie twierdź, że go wykonano. Wybierz jedną rekomendację; sformułuj najmocniejszy kontrargument samodzielnie, oznaczając go jako własny, a nie zewnętrzny audyt. Określ pierwszy mierzalny krok, kryterium niepowodzenia po dwóch rundach oraz fakt, który zmieniłby rekomendację.

## 7. Zwróć jedną kartę decyzji (maksymalnie jedna strona)
**KROK WSTECZ | [obszar] | [data] | po rundzie [n / NIEUSTALONE]**

- **Tryb i sygnały:** OK / UWAGA / ALARM / ESKALACJA; dowody i ograniczenia.
- **Co naprawdę powstaje:** trzy zdania na podstawie [n] rzeczywistych przykładów.
- **Wspólny mianownik:** wynik [n] | kontroler [n] | pomiar [n] | wniosek.
- **Kto rozstrzyga:** test / konwencja / prawda merytoryczna; wzorzec: jest / brak / zbędny.
- **Alternatywy:** pięć opcji z kroku 5, każda z kosztem i ryzykiem.
- **REKOMENDACJA:** dokładnie jedna, z uzasadnieniem.
- **Bilans mechanizmów kontroli:** przed [n] → po [n / prognoza].
- **Pierwszy krok i miara:** [...]. **Porażka po 2 rundach:** [...].
- **Niezależna weryfikacja:** metoda i miara; wykonano / tylko plan.
- **Najsilniejszy kontrargument:** [...].
- **Co zmieni rekomendację:** [...]. **Czego nie wiemy:** [...].
- **Decyzja człowieka:** [ ] akceptuję [ ] inna decyzja: [...].

## Reguła zakończenia
Nie blokuj pracy automatycznie i nie podejmuj decyzji za użytkownika. Nie dodawaj kolejnych reguł bez rozważenia usunięcia lub zmiany kroku. Nie przeprowadzaj ponownego pełnego audytu dla tego samego problemu po nieskutecznym „kroku wstecz”: eskaluj. Oddzielaj fakty, hipotezy i rekomendacje. Nie zużywaj dodatkowo płatnych usług tylko po to, by odtworzyć procedurę wielomodelową.

## Pochodzenie adaptacji
Adaptacja polskiego skilla „krok-wstecz” z repozytorium witczakm/step-back (wersja źródłowa 0.1.0, licencja MIT). Usunięto zależności Claude Code/Codex, marketplace, wywołania powłoki i wymaganie wielu modeli. Oryginalny automatyczny detektor signals.py zastąpiono jawną oceną danych przez agenta, co nie jest funkcjonalnie identyczne z uruchomieniem skryptu.
