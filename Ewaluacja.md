Ewaluacja składa się z 5 testów. W pierwszej sekcji przedstawiamy ich opisy. W drugiej prezentujemy wartości parametrów. Listingi będą skrócone wielokropkami dla podobnych wierszy względem pierwszej konfiguracji.

# Opis testów
**Pierwszy test** - najprostsza mapa. Rozwiązanie jest widoczne dla człowieka. Siatka w pełni połączonych skrzyżowań i niewielka liczba celów. Ryzyko stania w korku jest niewielkie i czas oczekiwania na skrzyżowaniach można zignorować.

**Drugi test** - duża liczba celów. Najkrótsza droga nie jest widoczna dla człowieka. Nie da się przejść przez wszystkie cele odwiedzając krawędzie maksymalnie jeden raz.

**Trzeci test** - średnia liczba celów. Skrzyżowania są rzadziej połączone. Mapa zawiera ślepe zaułki i niektóre drogi są dłuższe.

**Czwarty test** - dłuższy czas oczekiwania na zmianę sygnalizacji oraz więcej pojazdów względem poprzedniego testu. Wybór dłuższych dróg lub tych z mniejszą liczbą samochodów może przynieść lepsze rezultaty.

**Piąty test** - mapa połączona rzadziej względem poprzedniego testu oraz odrobinę większa liczba celów i pojazdów. Zwiększa korzyści wyboru dróg dłuższych oraz mniej zatłoczonych. 

# Wartości parametrów

Pierwsza konfiguracja: 
```python
# Map config
WIDTH = 400
HEIGHT = 400

# Roads config
MAP_FILLING = 1
ROAD_PADDING = 40

# Number of destinations 
NB_DESTINATIONS = 5

# Vehicles config
NB_DUMMY_VEHICLES = 2

# Traffic lights config
TRAFFIC_LIGHTS_CHANGE_TICKS = 5
TRAFFIC_LIGHTS_CHANGE_PERC = 1

# Simulation config
SEED = 0
WAIT_MS = 10

# Vehicle speed
VEHICLE_PROGRESS_STEP = 1

# Queue padding
QUEUE_PADDING = 20
```

Druga konfiguracja:
```python
...
# Number of destinations 
NB_DESTINATIONS = 60
...
```

Trzecia konfiguracja:
```python
...
# Roads config
MAP_FILLING = .72
...
# Number of destinations 
NB_DESTINATIONS = 12
...
```

Czwarta konfiguracja:
```python
...
# Roads config
MAP_FILLING = .72
...
# Number of destinations 
NB_DESTINATIONS = 12

# Vehicles config
NB_DUMMY_VEHICLES = 25

# Traffic lights config
TRAFFIC_LIGHTS_CHANGE_TICKS = 35
...
```

Piąta konfiguracja:
```python
...
# Roads config
MAP_FILLING = .5
...
# Number of destinations 
NB_DESTINATIONS = 20

# Vehicles config
NB_DUMMY_VEHICLES = 30

# Traffic lights config
TRAFFIC_LIGHTS_CHANGE_TICKS = 35
...
```