## Złota zasada  
Niniejsze zalecenia mają na celu poprawienie czytelności kodu. Istnieją (rzadkie) sytuacje, w których nie osiągają swojego celu. Kiedy piszesz kod, twoim priorytetem powinna być jego czytelność dla niezaznajomionego czytelnika  
  
## Styl kodu  
Styl kodu powinien być w pełni zgodny z konwencją [PEP 8](https://peps.python.org/pep-0008/)  
  
## Type Hinty  
Stosujemy type-hinty zgodnie z konwencją [PEP 484](https://peps.python.org/pep-0484/)  
  
## Docstringi  
Stosujemy doscstringi zgodnie z konwencją [PEP 257](https://peps.python.org/pep-0257/)  
  
## Cudzysłowy  
W przypadku zmiennych typu string stosujemy pojedyncze cudzysłowy dla pojedynczych znaków i podwójne cudzysłowy dla ciągów znaków  

## Dodatkowe skrypty

Wszystkie dodatkowe skrypty (pliki .py) mają być umieszczane w podkatalogu "src"  
Skrypty z testami umieszczane mają być w podkatalogu "test"  

## Sprity  

Sprity mają być umieszczane w podkatalogu "sprites"  
  
## Wybrane elementy konwencji PEP 8  
-Standardowe wcięcie to 4 spacje. Nie używamy tabulatora  
-Deklaracje i definicje klas i funkcji powinny być oddzielone dwoma pustymi linijkami. Deklaracje metod klasy powinny być oddzielone jedną linijką. Dopuszczalne jest oddzielanie dodatkowymi linijkami grup powiązanych funkcji, oraz pomijanie linijki pomiędzy powiązanymi jednolinijkowymi definicjami lub deklaracjami  
-Operatory: przypisania(=), zmieniającego przypisania(+=, -= itp.), porównania(==, <=, !=, is not, in itp.), oraz Boolowskie(and, not, or) powinny być poprzedzone i nastąpione spacją, np:  
x == y and y != z  
-W przypadku ciągów operacji o różnych priorytetach zaleca się grupowanie przy pomocy spacji poprzedzających i następujących operator o mniejszym priorytecie, np:  
x = a\*b + n\*m  
-*WAŻNE* - ciągi wyrażeń oddzielone przecinkami i zawarte w nawiasie piszemy ze "zbędnym" kończącym przecinkiem, z każdym wyrażeniem i nawiasem w oddzielnej linijce:  
  
SHAPES = [  
&ensp;&ensp;&ensp;&ensp;"circle".  
&ensp;&ensp;&ensp;&ensp;"square",  
]  
  
Taki zapis ułatwia modyfikacje listy w gicie  
-*WAŻNE* Komentarze - fałszywy komentarz jest gorszy niż brak komentarza. Komentarze powinny być poprawnymi zdaniami. Komentarze muszą być jasne i zrozumiałe dla czytelnika niezaznajomionego z kodem. Komentarze piszemy w języku angielskim.  
-Nazwy klas powinny być zapisane PascalCase'm  
-Nazwy funkcji i zmiennych powinny być zapisane snake_case'm  
-Nazwy stałych powinny być zapisane SNAKE_CASE'M_Z_DUŻEJ_LITERY  


