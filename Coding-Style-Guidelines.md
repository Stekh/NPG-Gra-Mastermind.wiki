## Złota zasada
Niniejsze zalecenia mają na celu poprawienie czytelności kodu. Istnieją (rzadkie) sytuacje, w których nie osiągają swojego celu. Kiedy piszesz kod, twoim priorytetem powinna być jego czytelność dla niezaznajomionego czytelnika

## Styl kodu
Styl kodu powinien być w pełni zgodny ze standardem [PEP 8](https://peps.python.org/pep-0008/)

## Type Hinty
Stosujemy type hinty zgodnie ze standardem [PEP 484](https://peps.python.org/pep-0484/)

## Wybrane elementy standardu PEP 8
-Standardowe wcięcie to 4 spacje. Nie używamy tabulatora\
-Deklaracje i definicje klas i funkcji powinny być oddzielone dwoma pustymi linijkami. Deklaracje metod klasy powinny być oddzielone jedną linijką. Dopuszczalne jest oddzielanie dodatkowymi linijkami grup powiązanych funkcji, oraz pomijanie linijki pomiędzy powiązanymi jednolinijkowymi definicjami lub deklaracjami\
-Operatory: przypisania(=), zmieniającego przypisania(+=, -= itp.), porównania(==, <=, !=, is not, in itp.), oraz Boolowskie(and, not, or) powinne być poprzedzone i nastąpione spacją, np:\
x == y and y != z\
-W przypadku ciągów operacji o różnych priorytetach zaleca się grupowanie przy pomocy spacji poprzedzających i następujących operator o mniejszym prorytecie, np:\
x = a\*b + n\*m