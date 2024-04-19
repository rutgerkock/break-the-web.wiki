# Performance test
Ik heb een performance test gedaan op [Autoscout24](https://www.autoscout24.nl/).

## Pagespeed mobiel
<img width="957" alt="Screenshot 2024-04-15 at 11 42 42" src="https://github.com/rutgerkock/break-the-web/assets/114153177/d440aa69-b60c-4b1e-8dff-5a2b37e6b36c">


## Pagespeed desktop
<img width="949" alt="Screenshot 2024-04-15 at 11 43 24" src="https://github.com/rutgerkock/break-the-web/assets/114153177/d8d2823e-1f49-4079-98ad-8a5982f447ea">


## Lightouse mobiel
<img width="598" alt="Screenshot 2024-04-15 at 11 45 19" src="https://github.com/rutgerkock/break-the-web/assets/114153177/26f6c232-2d79-49b2-99dc-da1972fd2337">


## Lightouse desktop
![image](https://github.com/rutgerkock/break-the-web/assets/114153177/85e8c056-4516-4a50-bacd-102b47a90c7b)

## Conclusies
Het laden van de JS duurt veruit het langst en is op zowel mobiel als desktop een groot verbeterpunt, onlangs dat de performance op desktop erg goed is. Op mobiel is ook de banner-afbeelding een groot probleem, het inladen van de afbeelding kost 2.6/4.3 secondes.

Ook is het DOM-bestand erg groot op telefoon wat impact heeft op de snelheid, en is er wat ongebrukte JS die opgeschoont kan worden.

# Javascript
De website werkt zonder Javascript voor geen meter, hier een lijstje van de dingen die niet werkte:
* Filtermenu
* Navigatiemenu
* Navigatie-dropdowns
* Reclames
* Favorieten lijst
* Sorteren
* Opslaan
* Zoekknop
* Verzekering linkjes

![image](https://github.com/rutgerkock/break-the-web/assets/114153177/4761f0f6-014b-4f5c-a7b6-50ec2a9eb723)
![image](https://github.com/rutgerkock/break-the-web/assets/114153177/71a100fe-ae4f-4fb0-8915-0b55b714a4b7)


# Afbeeldingen
Zoals zichtbaar bij de screenshots hierboven kunnen worden afbeeldingen zoals reclames gewoon genegeerd, die voegen ook niks toe aan de ervaring en is denk ik een prima oplossing. De afbeeldingen hebben wel alt-teksten die goed beschrijvend zijn.

Als afbeeldingen niet ingeladen kunnen worden, zoals hieronder, wordt het gewoon de achtergrond kleur totdat het ingeladen kan worden, of op de detaipagina, wordt het zwart. Dit is geen goede oplossing omdat het onduidelijk is of er een afbeelding komt, of dat er iets gebeurt. Er is onvoldoende feedback om duidelijk te maken of er uberhaupt iets komt.


![image](https://github.com/rutgerkock/break-the-web/assets/114153177/59f80d93-7d42-4e1f-bfc0-a6dbf2e2882d)

