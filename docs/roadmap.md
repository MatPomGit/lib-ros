# Plan rozwoju lib-ros

| Etap | Zakres | Kryterium odbioru | Status |
| --- | --- | --- | --- |
| 1 (0.1.0) | Pakiet, RosClient, mock, rclpy, discovery, odczyt, subskrypcje, QoS | Instalacja, testy offline, walidacja natywna | IMPLEMENTED / SYNTHETIC_CONSUMER_CI |
| 2 (0.2.0) | Publikacja, usługi, akcje, TF2, zegary, health | Testy integracyjne, jawne uprawnienia do operacji wykonawczych | IMPLEMENTED / SYNTHETIC_CONSUMER_CI |
| 3 (1.0.0) | Dwie niezależne aplikacje, E2E, stabilne API, wydanie | Potwierdzona zgodność, licencja, niezależna recenzja i zgoda | IN_PROGRESS |

Dowód syntetyczny dotyczy ścieżki odczytowej; nie stanowi walidacji operacji wykonawczych, sprzętu ani całego API. Wydanie i publikacja nie są automatyczne. Backend zdalny tylko przy potwierdzonym zapotrzebowaniu. Bez sterowników, GUI i duplikowania ROS.

## Najbliższe pakiety prac

**Wersja planu:** 1.1.0 · **Data:** 2026-12-03 · **Priorytet:** P0 (odbiór istniejących konfiguracji)

### Stan i dowody

`app-ros-monitor` używa `302ea868aaece3732a7d8bbb1fd1ef57989c7c03` ([CI odbiorcy](https://github.com/MatPomGit/app-ros-monitor/actions/runs/46293586537)). Zestaw ARC-Robo sprawdzony offline ma `083923ea45c9f7b72b47acb7499ebae8be555c69`. Bezpośrednie użycie biblioteki przez Robo Perception nadal jest planem.

### Następny pakiet prac

Udokumentować oba piny i ich zakresy. Oddzielić mock offline od syntetycznego Jazzy/Gazebo i sprzętu. Utrzymać odczyt bez aktuacji; nie aktualizować pinów automatycznie.

### Kryterium odbioru

Zapisać dokładne rewizje, polecenie i zakres faktycznie wykonanego testu. Walidacja sprzętu, zgoda na badanie i wydanie pozostają odrębnymi bramkami, jeśli dotyczą zadania.
