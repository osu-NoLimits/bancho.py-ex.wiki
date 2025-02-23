***

**channel**: `ex:submit` **NEW**
* _sends:_
```json
{
  "id": 219154,
  "mode": 0,
  "mods": 88,
  "pp": 221283.124,
  "sr": 90.73485416518942,
  "score": 88845,
  "max_combo": 3,
  "acc": 2.158273381294964,
  "n300": 3,
  "n100": 0,
  "n50": 0,
  "nmiss": 136,
  "ngeki": 1,
  "nkatu": 0,
  "grade": 1,
  "passed": false,
  "perfect": false,
  "status": 0,
  "client_time": "2025-02-02T11:10:58",
  "server_time": "2025-02-02T11:10:57.000379",
  "time_elapsed": 54540,
  "client_flags": 0,
  "client_checksum": "EXAMPLE",
  "rank": null,
  "beatmap_id": 372245,
  "player_id": 1316
}
```

***

**channel**: `ex:map_status_change` **NEW**
* _sends:_
```json
{
  "map_ids": [
    4840847,
    4888854,
    4892923,
    4894589,
    4918951
  ],
  "ranktype": "set",
  "type": "love"
}
```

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
