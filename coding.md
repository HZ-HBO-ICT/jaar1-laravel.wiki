# Aanwijzingen voor het programmeren

## Creëren van Models, Migrations en Controllers
De tool Artisan helpt je door veel gebruikte componenten voor je te genereren. Met name de Models, Migrations en Controllers. Een aantal van deze kunnen in combinatie met één command worden gegenereerd. Binnen deze applicatie wordt zo veel mogelijk de volgende combinatie gebruikt:
1. Het maken van een Model en een Migration
1. Het maken van een Controller met typehints naar het Model

Als we bij voorbeeld een Photo-model, -migration en -controller willen maken dan gebruik je de volgende commando's in deze volgorde:

`php artisan make:model Photo --migration`

`php artisan make:controller PhotoController --resource --model=Photo`

