
<img width="878" height="283" alt="{2DE631F2-2DF6-46C5-A3B1-8479A7B08C5A}" src="https://github.com/user-attachments/assets/e3cbb42f-c06d-45d3-93bf-0a2396c325d2" />
Obraz AI

Struktura ramki
ABBCCCCDDDEEEFFFGGGHHHIIIJJJKKKL

A - 1 dla wysyłanych danych

BB - prędkość transmisji 

01: 5 kbps

02: 10 kbps

03: 20 kbps

04: 31.25 kbps

05: 33 kbps

06: 40 kbps

07: 50 kbps

08: 80 kbps

09: 83.33 kbps

10: 95 kbps

11: 100 kbps

12: 125 kbps

13: 200 kbps

14: 250 kbps

15: 500 kbps

16: 1000 kbps

CCCC - ID ramki

DDD - dane [0] (8 bitów - max 255)

EEE - dane [1] 

FFF - dane [2]

GGG - dane [3]

HHH - dane [4]

III - dane [5]

JJJ - dane [6]

KKK - dane [7]

L - zawsze A na końcu danych

Przykład
1010207255255255255255255255255A

1 na początku

Prędkość 5 kbps

ID 207

dane ramek[0-7]: 255

A na końcu