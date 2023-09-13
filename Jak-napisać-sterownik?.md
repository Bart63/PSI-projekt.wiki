Należy stworzyć nową klasę dziedziczącą po klasie _Driver_ - katalog _drivers_ w projekcie.

# Opis klasy bazowej _Driver_

Klasa bazowa posiada w sobie pole `direction_decision` typu `List[Direction]`. Kiedy pojazd wkracza na skrzyżowanie, pobierany jest pierwszy element tej listy metodą `Driver.get_direction_decisions`. Jeżeli ta lista jest pusta lub zawiera niemożliwy kierunek do obrania, to wybierany jest losowy możliwy kierunek. Zadaniem sterownika jest więc zaludnienie tego pola w kierunki, których wybór zoptymalizuje czas i drogę potrzebną na przejście przez wszystkie cele i powrócenie do punktu startowego.

To zadanie możemy wykonać przy pomocy danych z API (następna sekcja). Wykorzystać je możemy w trakcie czterech zaimplementowanych wydarzeń.

1. `on_simulation_start` - metoda wykonywana tylko i wyłącznie na początku symulacji.
2. `on_road_start` - metoda wywoływana jest na samym początku drogi, na której się znaleźliśmy.
3. `on_tick` - metoda wywoływana jest przy każdej iteracji silnika.
4. `on_road_end` - metoda wywoływana jest przed dokonaniem wyboru następnego kierunku.

# API

API udostępnia aktualne dane z symulacji, na bazie których należy wykonać decyzję następnego kierunku samochodu. Mamy do dyspozycji

* `main_vehicle_pos: Tuple[float, float]` - pozycja naszego samochodu na mapie,
* `main_vehicle_direction: Direction` - obecny kierunek samochodu,
* `target_crossroad_pos: Tuple[float, float]` - pozycja docelowego skrzyżowania, do którego samochód obecnie jedzie,
* `target_crossroad_possible_directions: List[Direction]` - możliwe kierunki do obrania z tego skrzyżowania,
* `crossroads_pos_list: List[Tuple[float, float]]` - pozycje wszystkich skrzyżowań,
* `possible_directions: List[List[Direction]]` - możliwe kierunki wszystkich skrzyżowań, pozycja danych w liście koresponduje z tymi w poprzedniej strukturze - inaczej, dla tego samego indeksu możemy odczytać pozycję skrzyżowania oraz jego możliwe kierunki,
* `roads_length_per_crossroad: List[Dict[Direction, float]]` - długość dróg wychodzących z każdego skrzyżowania,
* `cars_on_road: List[Dict[Direction, int]]` - liczba samochodów na drogach z każdego skrzyżowania,
* `destinations_pos_list: List[Tuple[float, float]]` - pozycje celów do odwiedzenia (bez ostatecznego - początkowej pozycji),
* `final_destination_pos: Tuple[float, float]` - pozycja ostatecznego celu. Samochód powinien wrócić na pozycję początkową po odwiedzeniu wszystkich celów. Wtedy symulacja się kończy i podawane są stystyki w terminalu - czas i pokonana odległość.

Import API dokonujemy linijką:
```python
from simulation.api import API
```

Przykładowe pobranie danych z API:
```python
pos = API.main_vehicle_pos
```

Tak! Klasa API działa jak klasa **statyczna**, więc nie trzeba tworzyć obiektu i go przechowywać.

# Testowanie sterownika

Po napisaniu sterownika należy ustawić w pliku konfiguracyjnym _config.py_ jako stałą **MAIN_VEHICLE_DRIVER** obiekt stworzonego sterownika. Aby przetestować inne mapy można zmienić stałą **SEED**, rozmiar mapy **WIDTH** i **HEIGHT**, wypełnienie mapy **MAP_FILLING** (liczba skrzyżowań), liczbę innych samochodów **NB_DUMMY_VEHICLES**, liczbę celów **NB_DESTINATIONS**, czy czas zmiany sygnalizacji **TRAFFIC_LIGHTS_CHANGE_TICKS** wraz z procentem zmieniających się losowo świateł **TRAFFIC_LIGHTS_CHANGE_PERC**.