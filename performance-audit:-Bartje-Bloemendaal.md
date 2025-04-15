# Lighthouse test

## Totale score (Mobile):

![image](https://github.com/user-attachments/assets/e09d053c-71dc-4ae9-b4f2-17d2aa60659d)

### Diagnostics:

![image](https://github.com/user-attachments/assets/7a4244e0-460c-47c7-91ad-70f8357f41e2)

Negatief: 

1. **_LCP element:_** De LCP duurt 6.4 seconde om in te laden, zelfs met snel internet. Dit is dus hoe snel de gehele pagina was ingeladen: 

![image](https://github.com/user-attachments/assets/068dab3b-2ee1-47eb-b6fd-69f1ef972e19)

2. _**Serve images in next-gen formats:**_ Veel van de images worden ingeladen als png of jpg, het is belangrijk om hiervoor andere image formats te gebruiken voor snellere performance, maybe svg?
3. **_Reduce initial server response time:_** Heeft denk ik te maken met de server waarop de site runt, deze is vgm 'traag' waardoor het langer duurt om de site in te laden.
4. **_Eliminate render-blocking resources:_** Heeft denk ik te maken met hoe de code is geschreven en de plaats van code.
5. **_Reduce unused CSS :_** Veel css in de site word niet gebruikt, waardoor het word geflagged.
6. **_Page didn't prevent back/forward cache restoration :_** vele navigaties worden uitgevoerd door heen en terug te gaan, wat de site kan vertragen?
7. **_Preload Largest Contentful Paint image :_** Het is belangrijk om de images voor te laden om de LCP te verbeteren
8. **_Image elements do not have explicit width and height :_** Deze is vanzelf sprekend. De images missen een width en height die kan worden aangepast in css.
9. **_Serve static assets with an efficient cache policy_** Heeft (denk ik) te maken dat het belangrijk is om bepaalde statische assets (zoals images) op een optimale manier op te slaan.
10. **_Properly size images_** Ervoor zorgen dat gerendere images niet groter zijn in de site dan de orginele.
11. **_Avoid serving legacy JavaScript to modern browsers :_** Te maken met bijvoorbeeld styling in javascript. Omdat css (samen met HTML) als eerste word ingeladen in een DOM, duurt het langer om met javascript bepaalde styling in css aan te passen.

Positief: 

![image](https://github.com/user-attachments/assets/9f1da89f-0431-4ae8-b026-aefa7e65d2f3)

1. 

## Totale score (Desktop):

![image](https://github.com/user-attachments/assets/6992b30e-6d44-4115-9dc6-3a5ba579c742)

### Verschillen mobile:

1. De desktop test had dezelfde diagnostics als de mobile test. Alleen was de snelheid slomer, omdat nu meer content wordt ingeladen.
2. Een ander belangrijk ding is dat deze site (volgensmij) volledig is ingeladen met javascript.

# PageSpeed Insights

## Resultaat:

![image](https://github.com/user-attachments/assets/bbe30803-6e7e-4efa-9eda-b7291d1107a9)

### Verschillen:

![image](https://github.com/user-attachments/assets/4d61d483-156d-4b56-8a2a-064e278f3f62)

Volgens pagespeed insights is de desktop snelheid dermate sneller vergeleken met mijn lighthouse test.

# WebPageTest

## Totale score:

![image](https://github.com/user-attachments/assets/a5541269-ab72-449f-a8e0-d2aa3d29252b)

### Watefall:

![waterfall](https://github.com/user-attachments/assets/994a2858-44ac-4969-8403-f57f53cacc4a)

### Uitleg

De waterfall laat zien in welke volgorde bepaalde content wordt ingeladen, en hoelang dit duurt om in te laden. Je kan zien hoe het ongeveer 2.5 seconde duurt om de belangrijkste content (HTML) in te laden van de site, hierbij zit ook verbinding met de server. Vervolgens kan je zien hoelang het duurt om bepaalde css in te laden van de site. Je ziet hoe het meerdere dingen tegelijk uitvoert. Dit heeft te maken met de CPU die met meerdere cores werkt. Hoe ouder de telefoon, hoe minder cores, en hoe minder hij tegelijk kan renderen. Je kan vaak zien hoe een image het langste duurt om in te laden. 










