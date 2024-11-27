
***

**channel**: `rank`
* _accepts:_
```json
{
  "beatmap_id": 4870830,
  "status": 2,
  "frozen": true
}
```

***

**channel**: `restrict`
* _accepts:_
```json
{ 
  "id": 3,
  "userId": 3,
  "reason": "the owner cheats"
}
```
`The userId is the admin that is restricting the player`

***

**channel**: `unrestrict`
* _accepts:_
```json
{ 
  "id": 3,
  "userId": 3,
  "reason": "isn't a bad guy"
}
```
`The userId is the admin that is restricting the player`

***

**channel**: `wipe`
* _accepts:_
```json
{ 
  "id": 3,
  "mode": 0
}
```


***
**channel**: `alert_all`
* _accepts:_
```json
{ 
  "message": "Test"
}
```

***

**channel**: `givedonator`
* _accepts:_
```json
{ 
  "id": 3,
  "duration": "1w"
}
```
`Durations: (s/h/m/d/w)`

***

**channel**: `addpriv`
* _accepts:_
```json
{ 
  "id": 3,
  "privs": ["admin", "developer"]
}
```
`Privs: normal, verified, whitelisted, supporter, premium, alumni, tournament, nominator, mod, admin, developer`

***

**channel**: `removepriv`
* _accepts:_
```json
{ 
  "id": 3,
  "privs": ["admin", "developer"]
}
```
`Privs: normal, verified, whitelisted, supporter, premium, alumni, tournament, nominator, mod, admin, developer`

***
