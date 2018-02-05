[[_TOC_]]

## MVC, Repositories en Services

Klassediagram van een voorbeeld van een set met model, views controller en repository:
![mvc-repository](/uploads/ef6af696d13ace0521da335d9c20bd38/mvc-repository.png)

### Routers
Routers zijn componenten waardoor het Laravel Framework binnenkomende HTTP requests verwerkt tot HTTP responses. In principe houdt dit altijd in dat een methode wordt aangeroepen op een Controller-object. Laravel kent standaard de volgende routing bestanden:
web verantwoordelijk voor het routen van alle requests tbv de webapplicatie, inclusief AJAX requests binnen de webapplicatie
api verantwoordelijk voor het routen van api requests buiten de webapplicatie

In onze applicaties is het niet nodig om deze standaard set uit te breiden.

In het hoofdstuk [Routing](https://laravel.com/docs/5.5/routing) in de Laravel documentatie bevat de implementatie details hierover.

### Models 
Een Model is verantwoordelijk voor het onthouden van data. In Laravel zijn die gegevens opgeslagen in een database. Elke Model klasse representeert exact één tabel uit die database. Bij die verantwoordelijkheid hoort het opvragen, het opslaan, wijzigen en verwijderen van data en het leggen van relaties met andere Models.

### Views
Een View is verantwoordelijk voor de visuele representatie van de data, dus in feite het maken van de HTML-codes die de webpagina gaat vormen. De gebruikte template (AdminLTE) en template engine (blade) schrijft voor dat de volgende structuur moet worden gebruikt:

![view-hierarchy](/uploads/e419fd722b3acbfac955971e76ec4d87/view-hierarchy.png)

### Controllers
De Controller is verantwoordelijk voor het coördineren van Models en Views, zodat bij elke HTTP request de juiste views worden gecombineerd met de juiste data en dat de database op de juiste manier wordt aangepast. Onder deze verantwoordelijkheid vallen de volgende taken:
* Instantiëren van de juiste Views
* Ophalen van de juiste model(s) uit de database en deze koppelen aan de views
* Valideren van binnenkomende data uit bv Forms
* Creëren, Updaten en Deleten van Models met de juiste data

Afspraak is dat er zoveel mogelijk gebruik gemaakt wordt van [Resource Controllers](https://laravel.com/docs/5.5/controllers#resource-controllers) uit Laravel.

### Repositories
De methoden in de Controller klassen mogen niet te lang worden. Als er binnen extra handelingen moeten worden verricht dan de basistaken van de Controller, dan is een Repository klasse nodig. Een Repository klasse is verantwoordelijk voor het uitvoeren van complexere logica bij het ophalen, toevoegen, aanpassen en verwijderen van data uit de database dan wat eenvoudig met een Model mogelijk is. Denk hierbij aan:
* Filteren van data obv meegegeven parameters
* Het versturen van notificaties naar gebruikers bij het wijzigen van data
* Het berekenen van waarden die moeten worden opgeslagen
* etc.

Een repository kan ook worden toegepast als dezelfde logica (bv. filters) op meerdere pagina’s gebruikt moeten worden.

### Services
Een Service klasse is verantwoordelijk voor een taak die in principe niets met de database te maken heeft. Denk hierbij aan het versturen van notificaties, het aanroepen van een API van een andere applicatie, etc.

Het volgende communicatiediagram toont een voorbeeld hoe een BookRepository, aangestuurd vanuit een BookController samenwerkt met meerdere Services bij het creëren van een nieuw Book model.
![comm-repository-service](/uploads/484c39dff93617d08350c8bf63fb7690/comm-repository-service.png)
