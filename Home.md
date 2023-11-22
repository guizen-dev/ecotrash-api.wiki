Welcome to the ecotrash-api wiki!

# API Documentation

This page serves as documentation for the endpoints available in the API.

## The root url
```http://guizen.pythonanywhere.com/```

## User Endpoints

### Get All Users
```users/```

### Post a User
```users/```
```
{
    "f_name": "luara",
    "l_name": "Oliveira",
    "cpf": "55555555556",
    "cep": "55555555",
    "email": "asbfsa@fwaf.com",
    "password": 123
}
```

### Get / Put / Delete a specific user
```users/user_id/```


## Recycle Endpoints

### Get All Recycles
```recycle/```

### Post a Recycles
```recycle/```
```
{
    "quantity": "200",
    "type": "Papel",
    "ecopoint": "5"
}
```
_type can be: "Papel, "Plastico", "Vidro", "Metal", "Organico"_ **(sem acento!!!)**

### Get / Put / Delete a specific recycle
```recycle/recycle_id/```