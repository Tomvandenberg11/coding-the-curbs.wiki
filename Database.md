## Info over de database

We hebben een database aangemaakt om de reservering naartoe op te slaan. We konden helaas geen gebruik maken van de API van Coding the Curbs dus vandaar dat we zelf een database gemaakt hebben.

### Database connectie:

```javascript
export const connectDB = () => {
  MongoClient
    .connect(`mongodb+srv://codingthecurbsminor2022:${MONGO_PASS}@codingthecurbs.ln7wtad.mongodb.net/?retryWrites=true&w=majority`, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    })
    .then(connection => {
      const db = connection.db('reservations')
      reservationsCollection = db.collection('dcderservations')
    })
}
```


### Database Collection:
<img width="302" alt="Schermafbeelding 2022-06-21 om 11 59 44" src="https://user-images.githubusercontent.com/70572501/174773243-a2b237c7-27e1-4720-963a-35da6d429257.png">

### Implementatie:
```javascript
 <p><%= reservation.email %></p>
 <p>Kenteken: <%= reservation.kenteken %></p>
 <input type="number" name="code" value="<%= reservation.code %>" hidden>
```
