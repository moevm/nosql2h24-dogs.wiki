## ПОРОДЫ
### Получение всех пород
GET /api/breeds  
![image](https://github.com/user-attachments/assets/e828cd6b-5ec6-43e3-b525-47eb8440bec5)

### Получения одной породы
GET /api/breeds/{userId}  
![image](https://github.com/user-attachments/assets/6c7e39cc-191a-4763-a200-9c5723138640)   
Если ничего не найдено - придёт пустой ответ

### Получение краткой информации обо всех породах
GET /api/breeds/info  
![image](https://github.com/user-attachments/assets/2c68b4f5-e747-49ea-8ddd-62fb3c995b0d)


### Получение краткой информации об одной породе
GET /api/breeds/{id}/info  
![image](https://github.com/user-attachments/assets/e27e1505-8477-4569-94d8-06cc28f2d76c)   
Если ничего не найдено - придёт пустой ответ

***
## Пользователи
### Добавить пользователя   
POST /api/users   
![image](https://github.com/user-attachments/assets/2379b4ad-9725-4f38-a234-2a3338b61871)


### Проверить данные пользователя 
POST /api/users/{name}/{passwordHash}    
![image](https://github.com/user-attachments/assets/cc2f2810-b31a-40bb-99de-b1ec5d04efea)
![image](https://github.com/user-attachments/assets/ebc8ca8b-98c8-4ca0-aa41-27582234fba4)   
 при верных данных пользователя выдаются его данные, при неверных данных пользователя сервер выдаст ошибку

## Сделать пользователя админом
PUT /api/users/toAdmin/{name}    
![image](https://github.com/user-attachments/assets/68683ca3-721f-46d9-a04c-e4afb581007c)   

## Сделать пользователя не админом
PUT /api/users/toUser/{name}     
![image](https://github.com/user-attachments/assets/93afebe0-6579-4584-8bb1-a49384b9ba3c)
  
## Добавить любимую породу
PUT /api/users/addFavorite/{name}/{breedId}    
![image](https://github.com/user-attachments/assets/6a845c49-9f14-4178-9331-1768f73b98fe)

## Удалить любимую породу
PUT /api/users/removeFavorite/{name}/{breedId}    
![image](https://github.com/user-attachments/assets/e1414831-91e9-42dd-a38c-0efa3f2072da)

***
## События
### Получение всех событий
GET /api/events  
![image](https://github.com/user-attachments/assets/3182e49d-fdd5-4389-aa9a-62d27623bb66)

### получение всех событий по пользователю 
GET /api/events/{id}  
![image](https://github.com/user-attachments/assets/2bac9382-500f-41d5-83e8-0ecead7b9316)

### Добавление события
POST /api/events  
![image](https://github.com/user-attachments/assets/069e138f-d2ba-4f18-95c3-b15695e9f235)

### Удаление события
DELETE /api/events/{id}  
![image](https://github.com/user-attachments/assets/a099eee6-cb0b-4142-bbd6-e8792a273998)

