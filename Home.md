## 📯 Introductie
Ontwerp en maak voor een opdrachtgever een component of website op basis van een bestaande huisstijl. We hebben aan het begin van de sprint de opdracht gekregen om een living styleguide te maken. Dit heb ik [hier](https://github.com/luukbrauckmann/look-and-feel-living-styleguide/wiki/Formulieren-en-Knoppen-(Thomas)) gedocumenteerd. Daarna ben ik gaan werken aan de website van Coding the curbs. Ik heb een login scherm gemaakt. Dit was ook een user story. 

In de wiki zal ik uitleggen hoe het proces ging en waarom ik voor bepaalde keuzes heb gekozen.

## 📯 Analyseren
Aan het begin van de sprint zijn we met het hele coding the curbs team gaan zitten. Voor zover die gene aanwezig waren dan. We hebben alle componenten van de bestaande coding the curbs website onderzocht en verzameld in categorieen. Het was de opdracht om een webpagina te maken waarop je ziet hoe de site zich gedraagd en waarom bepaalde elementen op bepaalde plekken zitten met live voorbeelden en code. Daarna ben ik gaan kijken welke onderdelen ik vanuit de styleguid kan toepassen op mijn huidige project voor coding the curbs. Mijn plan was al om een formulier te maken en dat kwam goed uit. Ik heb onderzoek gedaan naar een inlog formulier. De bedoeling was om met javascript in te kunnen loggen en dat heeft gewerkt.

## 📯 Ontwerpen
Voor de styleguide hadden we in het begin als groep niet echt een vast ontwep waar we ons aan hielden. Ik ben gegaan voor een twee column layout en dat is er zo uit gekomen:

![](https://user-images.githubusercontent.com/60781257/202399681-62717b9e-cdda-43c3-8153-02099c947a34.png)

Daarna heeft Luuk een klein ontwerp gemaakt voor de website en zijn alle pagina's samengevoegd. Ik heb mezelf daarna aan het ontwerp van de coding the curbs website gehouden doormiddel van de styleguide die gemaakt is. Ik heb het inlog scherm gemaakt zoals de formulieren horen.

![Untitled](https://user-images.githubusercontent.com/60781257/205965295-c0ebfefe-ee2b-4707-be95-24a63ad0046a.png)

## 📯 Bouwen
Het bouwen in een groot team is soms nog wel een uitdaging. Dat is omdat je niet altijd even goed weet wat de rest aan het doen is en hoe hun de opdrachten zien. Of omdat je niet zeker weet of het werk eignelijk wel gedaan wordt. Er waren een hele hoop mensen uit het groepje steeds niet en dat maakt het best lastig. Uiteindelijk hebben we een goeie website neergezet met leuke technieken er achter.

Voor mij waren de `<pre>` en `<code>` tags helemaal nieuw. Het was in het begin een beetje lastig omdat de code die ik neerzette in de `<pre>` tags te veel insprong. Dit komt omdat hier de letterlijke tekst wordt weergegeven, dat betekend dat alle tabjes ook worden meegestuurd naar de webpagina toe.

```
<!--			-->::placeholder { 
<!--			-->	color: var(--gray);
<!--			-->}

<!--			-->.isEmpty::placeholder {
<!--			-->	color: var(--red);
<!--			-->}
```

Misschien niet de beste manier. Maar het werkt!

Na de styleguide ben ik zoals eerder vermeld gaan werken aan mijn eigen project. Veel fijner want Milan en ik delen het zelfde brein op het gebied van websites maken. Ik vond het leuk om een inlog pagina te maken in JavaScipt. Het is echter wel hard-coded maar dat moet de pret niet bederven. Dit is mijn inlog functie in JavaScript.

```
function acceptLogin() {
    inlog.classList.toggle("active")
}

var attempt = 3;

function validate() {
    var username = document.getElementById("username").value;
    var password = document.getElementById("password").value;

    if (username == "admin" && password == "admin") {
        acceptLogin();
    return false;
    }

    if (username == "Milan" && password == "worst") {
        acceptLogin();
    return false;
    }

    if (username == "Thomas" && password == "kaas") {
        acceptLogin();
    return false;
    }

    else {
        attempt --;
        alert("You have left "+attempt+" attempts");

    if(attempt == 0) {
        document.getElementById("username").disabled = true;
        document.getElementById("password").disabled = true;
        document.getElementById("submit").disabled = true;
        return false;
        }
    }
}
```

Dit is een simpele funcite waar je aan de hand van gegeven waardes controleerd of ze juist zijn of niet met if statements. Een admin kan alleen inloggen als het wachtwoord en de gebruikersnaam exact admin is. Doormiddel van de funcite acceptLogin() veegt het inlog vnster weg en kan je de webapplicatie bedienen. In de toekomst heb ik het plan om sessions te gebruiken waarbij je ingelogd blijft met je account. Als je op dit moment de website ververst moet je weer opnieuw inloggen.

## 📯 Testen
Het inloggen ging niet in een keer goed dus ik heb veel moeten testen. Ik heb op internet verschillende manieren van hard-coded inloggen gevonden en ik heb de juiste gebruikt.

## 📯 Intergreren
Ik heb doormiddel van github mijn veranderingen kunnen toepassen en live kunnen zetten op het internet. Samen met Milan werk ik in één project dus daarom is het handig dat het ergens centraal staat waar we allebij makkelijk bij kunnen komen om er aan te werken.