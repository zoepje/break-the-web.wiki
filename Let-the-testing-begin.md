# Performance test
Ik heb mijn middelbare school website getest www.bertrand.nl. Uit de lighthouse performance test voor desktop kwam een score van 99. Dit is een veel betere score dan dat ik had verwacht. Er waren wel een aantal punten die nog verbeterd konden worden:

* **Page prevented back/forward cache restoration:** Dit betekend dat er geen bfcache wordt aangemaakt waardoor als je terug navigeert naar een pagina wordt deze pagina helemaal opnieuw geladen. Dit kan niet opgelost worden doordat de website gebruik maakt van delegate.

* **Minify JavaScript:** Door whitespace en ongebruikte code te deleten hoeft de browser minder data op te halen. 

* **Properly size images:** De fotos die op de website gebruikt worden, zijn kleiner weergegeven dan wat ze werkelijk zijn.

* **Reduce unused CSS:** Er is CSS code die niet gebruikt wordt door dit te deleten zorg je ervoor dat de browser minder data hoeft op te halen en wordt de website wat sneller. 

<img width="468" alt="Screenshot 2024-04-16 at 1 57 31 PM" src="https://github.com/zoepje/break-the-web/assets/144004461/7ec65738-74be-4785-b57d-83458038d4fc">
<img width="468" alt="Screenshot 2024-04-16 at 1 58 36 PM" src="https://github.com/zoepje/break-the-web/assets/144004461/d99dfd0a-1522-4cdd-8ce3-8f28b2a1546b">

***

Voor mobiel kwam er een score van 97 uit, naast de verbeterpunten voor desktop kwam er nog een verbeterpunt uit de test:

* **Largest Contentful Paint element:** Het grootste element dat moet worden geladen duurt iets te lang met laden op de telefoon.

<img width="468" alt="Screenshot 2024-04-16 at 2 30 24 PM" src="https://github.com/zoepje/break-the-web/assets/144004461/ace15dc1-124f-44a6-a7a2-ea00ef1766d7">
<img width="468" alt="Screenshot 2024-04-16 at 2 25 39 PM" src="https://github.com/zoepje/break-the-web/assets/144004461/c0479f81-d5a5-4f62-9f7f-91deccb83219">

# Afbeeldingen
Als ik de afbeeldingen uit is de website ineens best wel leeg. Je kunt nog steeds door de website navigeren, maar niet alle images hebben een alt waardoor je niet weet wat er hoort te staan. Ze maken gebruik van afbeeldingen als achtergrond waardoor 

<img width="800" alt="Screenshot 2024-04-19 at 10 27 57 AM" src="https://github.com/zoepje/break-the-web/assets/144004461/447da7ed-dbf0-4614-a794-9418ee62092f">

# Mouse/trackpad
Ik heb de website proberen te bedienen zonder mijn muis te gebruiken. Ik heb door de website gaan tabben en er is geen focus om de elementen waardoor je niet ziet waar je op de website bent. 

# JavaScript
Als je JavaScript uit hebt staan dan werkt het menu op de mobiel niet meer, waardoor je niet meer door de site kan navigeren. Ook is de carrousel weg met quotes van leerlingen inplaats hiervan zie een heel groot gekleurd vak.

https://github.com/zoepje/break-the-web/assets/144004461/ba8d153c-0d23-40a3-8bbb-f299e52ca10b

# Ad/content blockers
De website werkt nog steeds goed als je een ad/content blocker gebruikt.