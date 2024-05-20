# Setup
Będziemy używać dwóch struktur danych.
* Słownika answer_list przechowującego wszystkie możliwe układy kolorowych pionków.
* Słownika score_dictionary o strukturze {guess: {answer: score}}. Guess i answer to elementy answer_list. Score to przechowuje liczbę białych i czarnych pionków, które otrzymane zostaną przy danej kombinacji guess i answer.

Kolory pionków są reprezentowane przez liczby naturalne, począwczy od '1'.

# Algorytm
## Pierwszy ruch

Pierwszą kombinacją jest "1122",
**(label)**
otrzymujemy odpowiedź w postaci liczby białych i czarnych pionków (response).

Usuwamy z answer_list kody, które nie mogły dać danej odpowiedzi.
Usuwamy te kody także ze score_dictionary (z kluczy guess oraz answer).

## Wybór następnego ruchu (minmaxing function)

```
def minmax(score_dictionary) -> next_guess
    for each guess in score_dictionary:
        for each possible score:
            count all the answers that match it
    
        highlight the score with the most matching answers

    From all higlighted score choose the one with least matching answers
```

Jako następny ruch wybieramy kombinację zwracaną przez powyższą funkcję.

Powtarzamy proces począwszy od **(label)**.
# Źródła
https://betterprogramming.pub/solving-mastermind-641411708d01

https://github.com/aydinschwa/Mastermind-AI 
