#### How to access the GET parameters after “?” in Express?
https://stackoverflow.com/questions/17007997/how-to-access-the-get-parameters-after-in-express
#### 4.x API
http://expressjs.com/en/api.html

```
app.get('/sample/:id', routes.sample);
```
Use **`req.params.id`** to get the parameter (e.g. 2 in /sample/2).

For url like `/sample/2?color=red` **`req.query.color`** will return value.
