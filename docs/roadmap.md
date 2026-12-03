# Plan rozwoju lib-ros

| Etap | Zakres | Kryterium odbioru | Status |
| --- | --- | --- | --- |
| 1 (0.1.0) | Pakiet, RosClient, mock, rclpy, discovery, odczyt, subskrypcje, QoS | Instalacja, testy offline, walidacja natywna | IMPLEMENTED / VALIDATION_PENDING |
| 2 (0.2.0) | Publikacja, usługi, akcje, TF2, zegary, health | Testy integracyjne, jawne uprawnienia do operacji wykonawczych | IMPLEMENTED / VALIDATION_PENDING |
| 3 (1.0.0) | Dwie niezależne aplikacje, E2E, stabilne API, wydanie | Potwierdzona zgodność, licencja, niezależna recenzja i zgoda | IN_PROGRESS |

Wydanie i publikacja nie są automatyczne. Backend zdalny tylko przy potwierdzonym zapotrzebowaniu. Bez sterowników, GUI i duplikowania ROS.

## Najbliższe pakiety prac

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (kolejny etap po P0)
**Szacunek:** 2–3 PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

### Punkt wyjścia

0.2.0: mock i natywne ROS 2. `app-ros-monitor` ma udokumentowaną syntetyczną integrację Jazzy. Bieżące Library CI jest zielone; brak podstaw do ogłaszania walidacji sprzętowej.

Wersja źródłowa zapisana w metadanych: `0.2.0`.

Źródła: [main c1a4400f54](https://github.com/MatPomGit/lib-ros/commit/c1a4400f548ee3762b1cf0fd06f2bd9e92e67378) · [README](https://github.com/MatPomGit/lib-ros/blob/c1a4400f548ee3762b1cf0fd06f2bd9e92e67378/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-ros/blob/c1a4400f548ee3762b1cf0fd06f2bd9e92e67378/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-ros/blob/c1a4400f548ee3762b1cf0fd06f2bd9e92e67378/src/lib_ros/_mock.py).

### Kolejność realizacji

1. **Pierwsze zadanie.** Przypiąć bieżące SHA i odtworzyć znany scenariusz Jazzy dla discovery, odczytu, subskrypcji, TF2 i domyślnej blokady zapisu. Oddzielić testy mock od natywnych.
2. **Weryfikacja.** Zbudować wheel i zweryfikować import bez ROS oraz uruchomienie z natywnym backendem. Zapisać wersje ROS/Pythona, zakres i wynik dla `app-ros-monitor`.
3. **Odbiór i dalszy zakres.** Jeśli warunki utrzymania wymagają drugiego odbiorcy, potwierdzić go testem zamiast wpisu deklaratywnego. Sprzęt i zapis poza pierwszym odbiorem; licencje i zgoda osobno.

### Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
