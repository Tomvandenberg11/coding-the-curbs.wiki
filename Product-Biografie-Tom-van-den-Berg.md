## Week 1
### Proces
In deze week zijn we als eerste begonnen met een debriefing van het project en met vragen opstellen aan de opdrachtgever. Daarna zijn we naar het bedrijf geweest voor een uitleg over het project. Daar hebben we een briefing gehad van Iskandar over Coding the Curbs. Daarna zijn we met z'n allen aan de slag gegaan om de debriefing aan te passen en op te sturen naar de opdrachtgever. Toen hebben we besloten dat ik de communicatie met de opdrachtgever zou doen voor de rest van het project. Deze week heb ik ook de opzet gemaakt voor het project. We hebben besloten om het project server-side te maken, omdat we waarschijnlijk een API krijgen voor reservering, dus het is het handigst als de data server-side geregeld wordt. Deze week hadden we ook een gesprek met Robert om alles een op een rijtje te zetten en om ons plan te bespreken. Ook had ik deze week code en design reviews met Koop en Joost, maar omdat we de eerste week nog niet veel hadden om te laten zien gingen deze reviews ook vooral over het project zelf en het concreet maken van wat we wilden maken.

### Werkwijze en de planning
Ik heb meegewerkt aan de debriefing verder heb ik het project opgezet met de server en in GitHub, zodat we hier de rest van de weken met z'n allen aan kunnen werken. 

## Week 2
### Proces
In deze week zijn we begonnen met het coderen van de applicatie. Ik had maandag de stylegids van Coding the Curbs gekregen van Iskandar, dus dit hebben we vervolgens geïmplementeerd in de designs en in de code, waarna ik de header en footer in de applicatie heb gemaakt, samen met een aantal pagina's. Tijdens de code reviews zei Joost dat het heel handig is om een GitHub projects op te zetten, en deze te koppelen aan de issues die we hebben in het project. Deze heb ik toen opgezet met de issues die we al hadden. In deze week is het ook duidelijk geworden dat we de API van Coding the Curbs niet kunnen gebruiken. We hebben daarom een eigen database opgezet met MongoDB.

### Iteraties
<img height="500" alt="Screenshot 2022-06-15 at 11 03 57" src="https://user-images.githubusercontent.com/15887761/173788540-efffc6f9-d2e0-44fd-a572-0ca1221c16f4.png">

### Schetsen & testen
Op vrijdag hebben we weer een gesprek gehad met Iskandar. Hij was tevreden met hoe het eruit zag. 

## Week 3
### Proces
In deze week heb ik het project opgedeeld in modules en routes. Hierdoor is ons project veel overzichtelijker geworden en is het een stuk makkelijker om samen te werken, omdat er minder merge conflicts voorkomen. 

```javascript
import express from 'express'

import { homeRoute } from "./routes/home.js";
import { verifyRoute } from "./routes/verify.js";
import { addTimeRoute } from "./routes/addTime.js";
import { reservationRoute } from "./routes/reservation.js";
import { timeListRoute } from "./routes/timelist.js";
import { verifyCodeRoute } from "./routes/verifyCode.js";
import { offlineRoute } from "./routes/offline.js";
import {checkVerifyRoute} from "./routes/checkverify.js";
import { noworlater } from './routes/noworlater.js';
import { successfulRoute } from './routes/successful.js';

export const router = express.Router()

router
  .get('/', homeRoute)
  .get('/verify', verifyRoute)
  .get('/manage', checkVerifyRoute)
  .post('/addTime', addTimeRoute)
  .post('/reservation', reservationRoute) 
  .get('/timeList', timeListRoute)
  .post('/verifyCode', verifyCodeRoute)
  .post('/checkVerify', checkVerifyRoute)
  .get('/offline', offlineRoute)
  .get('/noworlater', noworlater)
  .get('/successful', successfulRoute)
```

### Werkwijze en de planning
Deze week hadden we wat onduidelijkheden over wat de opdrachtgever uiteindelijk verwachtte van ons. Daar heb ik het tijdens de code review met Koop en het coachgesprek met Robert over gehad. Na aanleiding hiervan hebben we een vragenlijstje opgesteld voor de opdrachtgever om het voor ons duidelijker te krijgen. We hebben tijdens het gesprek voorgesteld om een kaart aan het ontwerp toe te voegen zodat gebruikers kunnen zien waar ze nog meer kunnen reserveren als de huidige plek vol is. 


## Week 4
### Proces
Deze week heb ik ervoor gezorgd dat een gebruiker alleen zijn/haar reserveringen kan beheren. De gebruiker moet de e-mail en kenteken invoeren, waarna de gebruiker een e-mail krijgt met een bevestigingscode. Als deze code overeen komt met het kenteken en e-mail kan de gebruiker de reservering beheren.  

<img width="750" alt="Screenshot 2022-06-15 at 11 24 17" src="https://user-images.githubusercontent.com/15887761/173793262-d437cc3a-8903-4d83-a110-9f703b186053.png">
<img height="500" alt="Screenshot 2022-06-15 at 11 25 07" src="https://user-images.githubusercontent.com/15887761/173793418-a7851987-4f93-4241-9980-83e5b2851862.png">

Hierbij heb ik gebruik gemaakt van de `nodemailer` package, waarbij er via Gmail een mail verstuurd kan worden. 

```javascript
const mailOptions = {
        from: '"Coding the Curbs" <codingthecurbs@gmail.com',
        to: email,
        subject: 'Je bevestigingscode voor ' + plate,
        html: "Hallo!<br><p>Hierbij je bevestigingscode: <br><b>" + userCode + "</b><br><br>Hiermee kan je je reservering wijzigen of verwijderen. <br><br>Groetjes,<br>Coding the curbs</p>"
      }
```

Verder heb ik samen met Fabian ervoor gezorgd dat de gemaakte reserveringen verwijderd kunnen worden. We waren hier vrij lang mee bezig, omdat er in de MongoDB documentatie stond dat `deleteOne()` gebruikt moest worden. Na verder onderzoek te hebben gedaan, kwamen we erachter dat het met `.remove()` verwijderd wordt uit de database.

### Iteraties
We 

### Werkwijze en de planning

### Schetsen & testen

## Week 5
### Proces

### Iteraties

### Werkwijze en de planning

### Schetsen & testen
