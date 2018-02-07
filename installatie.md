# Aanwijzingen voor de installatie van een nieuwe applicatie
Om te kunnen beginnen met het ontwikkelen van een nieuwe applicatie staan in dit hoofdstuk een aantal aanwijzingen zodat de ontwikkelomgeving compleet is ingericht.

## Dependencies
Elke applicatie heeft in ieder geval de volgende dependencies:
* PHP >= 7.0.0 (voor Laravel 5.5)
* Composer
* [Laravel 5.5](https://laravel.com/docs/5.5)
* [AdminLTE](https://adminlte.io/themes/AdminLTE/) via de Laravel integratie van [Jeroen Noten](https://github.com/jeroennoten/Laravel-AdminLTE)
* [Laravel-lang](https://github.com/caouecs/Laravel-lang) voor de language files

## Installatie
### Stap 1: Creëren van een nieuwe Laravel installatie
Volg de aanwijzingen uit de [documentatie](https://laravel.com/docs/5.5/installation) van Laravel. 

**Let op:** gebruik `snake_case` voor de naam van het project.

### Stap 2: Configureren van de installatie
Zie de stappen in het hoofdstuk *Configuration* in de Laravel installatiehandleiding. 

Bij de stap **Application key** wordt het .ENV bestand aangemaakt. Dit bestand is uniek voor elke (ontwikkel)omgeving waarop de applicatie staat en wordt dus niet gedeeld via Git. 
wijzig de volgende instellingen in dit .ENV bestand:
* APP_NAME krijgt de naam van de applicatie

Pas deze wijzigingen (zowel APP_KEY als APP_NAME) ook toe in het `.env.example` bestand. Dit bestand wordt wel gedeeld tussen omgevingen, en kan dan eenvoudig worden gekopieerd bij het inrichten van een nieuwe omgeving. 

Wijzig bij **Additional configuration** in ieder geval de volgende settings (in `config/app.php`) naar:
* 'timezone' => 'Europe/Amsterdam',
* 'locale' => 'nl',

### Stap 3: Koppelen met de database
Het is voorgeschreven te werken met een MySQL database. De nieuwe applicatie krijgt een eigen database. configureer de verbinding met de database in het .env bestand met de volgende instellingen:
* DB_CONNECTION=mysql
* DB_HOST=127.0.0.1
* DB_PORT=3306
* DB_DATABASE=homestead
* DB_USERNAME=homestead
* DB_PASSWORD=secret


### Stap 4: Installatie van AdminLTE template
Volg de aanwijzingen voor installatie in de documentatie. Let op dat stap 2 hier overbodig is.

Vervolgens moet de configuratie worden gepubliceerd door hoofdstuk 5 uit de documentatie te volgen. Stel in het bestand `config/adminlte.php` de volgende parameters in:
* Title: ook weer de naam van de applicatie
* Logo: Een coole representatie van de naam dat als logo wordt gebruikt 
* Logo_mini: Een afkoring van het Logo
* Skin: welke kleur accenten moeten worden getoond
* Layout: zie de *Layout options* in de demo van AdminLTE

Ten slotte moeten de views worden gepubliceerd door de stappen uit hoofdstuk 7 van de documentatie te volgen.


### Stap 5: installeren van de language files
Voer de aanwijzingen uit voor de installatie via Composer voor Laravel 5.*.

Kopieer vervolgens de map `vendor/caouecs/laravel-lang/src/nl` naar `resources/lang`, zodat daarbinnen twee mapjes staan: en en nl.

## .gitignore bestand
In .gitignore staat regels over welke folders en bestanden door Git mogen worden genegeerd. De basis Laravel .gitignore bevat al alles waar Laravel rekening mee houdt, waaronder:
- .ENV bestand, dat voor elke werk/productieomgeving uniek moet zijn
- storage folder

Deze regels zeggen echter niets over IDE verwante bestanden. Daarom is het beter om het volgende .gitignore bestand te gebruiken: [link naar gist](https://gist.github.com/dwaard/dff3bd1305d322af9ba531d5c8a80d08). Download dit bestand ne vervang het originele .gitignore bestand voor dit bestand.