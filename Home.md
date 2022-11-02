Welcome to the python hulp wiki!


# For loops
fruits = ["apple", "banana", "cherry"]
for x in fruits:
  print(x) 

uitkomst 
`apple
banana
cherry`

# Handige links!
Opdracht 1
Wat is de output van het volgende programma?
prnt("Wat is je geboortedatum?")
**Het programma geeft als output een foutmelding op het scherm**


Opdracht 2
Hoe geef je in Python gemakkelijk een volgende regel aan?
**Met de optie \n, wat staat voor newline**


Opdracht 3
Wat is het verschil tussen een int en een float?
**Je kan commagetallen hebben bij een float en bij een int niet. Een float kan dus decimaal zijn.**


Opdracht 4
Wat voor data type is het volgende voorbeeld:
**True**
**boolean**


Opdracht 5
Wat is de output van:
`print(6 // 4)`
**1**

**Uitleg:**
**In Python gebruikt je de dubbele slash // om een vloerdeling uit te voeren. Deze // deelt het eerste getal door het tweede getal en rondt het resultaat af op het dichtstbijzijnde gehele getal.**

Opdracht 6
Als je het volgende stukje code uitvoert:
`var = 1`
`print(Var + 1)`
Dan krijg je een foutmelding. Waarom is dat?
**de var in de print heeft een hoofdletter**


Opdracht 7
Wat is de output van:
`a = "1"`
`b = "2"`
`print(a + b)`
**12**

**Uitleg:**
**Dit is geen som maar gewoon getallen/woorden achter elkaar zetten.**

Opdracht 8
Programmeurs gebruiken comments om stukjes code te verduidelijken aan collega-programmeurs. Welke symbool gebruik je in Python om een comment aan te geven?
**#**


Opdracht 9
Je wilt een programma maken dat iemand vraagt om zijn salaris in te voeren, zodat later de belasting daarover berekend kan worden. Met welke regel code doe je dat?
**salaris = int(input("Hoeveel verdien je?"))**


Opdracht 10
Wat is de output van het volgende stukje code:
`x = 1`
`if x == 2:`
    `print("twee")`
`elif x == 3:`
    `print("drie")`
`elif x == 1:`
    `print("een")`
`else:`
    `print(1)`
**een**


Opdracht 11
Stel je hebt het volgende stukje code:
`for i in range(2, 8):`
`print("print het getal", i)`
Welke getallen worden dan als output weergegeven?
**getal 2 t/m 7**


Opdracht 12
Stel je wilt de getallen tussen 0 en 200 weergeven, beginnend bij 0 en steeds in stapjes van 10, dus 0, 10, 20, 30, etc. Hoe schrijf je dit op?
**for i in range(0, 200, 10):**


Opdracht 13
Met welk statement kun je direct een loop beëindigen?
**break**


Opdracht 14
Wat is de output van het volgende stukje code:
`numbers = [10, 5, 7, 2, 1]`
`print(numbers)`
**[10, 5, 7, 2, 1]**


Opdracht 15
Stel je hebt de volgende list: 
`numbers = [1, 2, 3, 4, 5, 6, 7].`
Je wilt als output op het scherm het aantal elementen in de list (7) zien. Welk statement gebruik je daarvoor?
**print(len(numbers))**

## Programmeren met Python deel 2

Opdracht 16
Je wilt weten hoeveel m3 water er in jouw zwembad past. Daarvoor schrijf je onderstaand programma: 

`lengte = input("Hoe lang is je zwembad? (in meters")`
`breedte = input("Hoe breed is je zwembad? (in meters")`
`diepte = input("Hoe diep is je zwembad? (in meters")`
`inhoud = lengte * breedte * diepte`
`print("Jouw zwembad heeft als hij helemaal vol is", inhoud, "m3 water")`

Alleen wanneer je deze runt, dan krijg je de volgende foutmelding:

`Traceback (most recent call last):`
`line 5, in <module>`
    `inhoud = lengte * breedte * diepte`
`TypeError: can't multiply sequence by non-int of type 'str'`

Wat gaat hier fout? Leg uit en laat de juiste code zien. Je hoeft alleen de fout te verbeteren en die te laten zien, niet alle code.
**`lengte = int(input("Hoe lang is je zwembad? (in meters"))`**
**`breedte = int(input("Hoe breed is je zwembad? (in meters"))`**
**`diepte = int(input("Hoe diep is je zwembad? (in meters"))`**
**`inhoud = lengte * breedte * diepte`**
**`print("Jouw zwembad heeft als hij helemaal vol is", inhoud, "m3 water")`**


**Uitleg: **
**Je kan een string of list niet keer een string of list doen, je moet de string eerst converten naar een float of int**

Opdracht 18
Om een lijstje van 15 getallen te maken, heb je het volgende programma geschreven

`my_list = [] `
`for i in range(15):`
    `my_list.append(i += 1)`
`print(my_list)`

Maar je krijgt de foutmelding: 

invalid syntax

Wat gaat hier fout? Leg uit en laat de juiste code zien. Je hoeft alleen de fout te verbeteren en die te laten zien, niet alle code.
`**my_list = [] **`
`**for i in range(15):**`
    `**my_list.append(i + 1)**`
`**print(my_list)**`


**Uitleg:**
**De = is overbodig**

Opdracht 19
Je schrijft een programma, waarbij je een getal moet invoeren. Vervolgens wordt een bepaalde regel een aantal keren geprint en dat aantal is gelijk aan het getal dat je hebt ingevoerd. Dus als je als getal 8 ingeeft, wordt de zin 8 keer afgedrukt. Jouw script is als volgt:

`count = int(input("Typ een getal"))`
`while number < count:`
    `print("Print deze regel", getal, "keer uit")`
    `number += 1`

Je krijgt helaas de volgende foutmelding:

`Traceback (most recent call last):`
`line 2, in <module>`
`while number < count:`
`NameError: name 'number' is not defined`

Wat gaat hier fout? Leg uit en laat de juiste code zien. Je hoeft alleen de fout te verbeteren en die te laten zien, niet alle code.
**`count = int(input("Typ een getal"))`**
**`number = 0`**
**`while number < count:`**
    **`print("Print deze regel", number, "keer uit")`**
    **`number += 1`**


**Uitleg:**
**getal is niks dus die word verandert naar getal en number word nergens aangemaakt dus we maken number aan als 0**

Opdracht 20
`**print("My name is ", end="")**`
`**print("James Bond.")**`

`**Er mist een " **`
