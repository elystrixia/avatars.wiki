# VK
### Для взаимодействия с api можно использовать vk sdk
* ✔️ Можно сменить аватарку
* ✔️ Можно изменить данные пользователя, но через Standalone
### Авторизация
* Авторизация может быть произведена с помощью 0Auth или VK ID для Standalone <br>
* Ссылка на документацию для получения токена для серверных запросов <br>
https://dev.vk.com/ru/api/access-token/authcode-flow-user <br>
* Для запроса нужен client_id, который можно получить создав вк приложение по ссылке ниже <br>
https://vk.com/editapp?act=create
### Аватарка
Чтобы поменять аватарку нужно использовать методы:
* photos.getOwnerPhotoUploadServer
* photos.saveOwnerPhoto
### Данные пользователя
Чтобы поменять данне пользователя нужно использовать Standalone метод
* account.saveProfileInfo 
# GitHub
### GitHub имеет RestAPI и GraphQL API
* ❌ Нельзя сменить аватарку
* ✔️ Можно изменить данные пользователя
### Авторизация
* Авторизация может быть произведена с помощью 0Auth
* Для авторизации нужно зарегистрировать Github app или 0auth app. Ссылка с планом создания ниже <br>
https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app
### Данные пользователя
Пример запроса для обновления имени:
```
   const token = 'your_access_token'; // Токен доступа, полученный через OAuth
   const url = 'https://api.github.com/user';

   fetch(url, {
     method: 'PATCH',
     headers: {
       Authorization: `Bearer ${token}`,
       'Content-Type': 'application/json',
     },
     body: JSON.stringify({
       name: 'new name', // Замените 'new name' на имя, которое вы хотите установить
     }),
   })
     .then(response => response.json())
     .then(data => console.log(data))
     .catch(error => console.error('Error:', error));

```
# Telegram
* ✔️ Можно сменить аватарку через бота
* ✔️ Можно изменить данные пользователя
# Discord
* ❌ Нельзя сменить аватарку
* ❌ Нельзя изменить данные пользователя
# Steam
* ❌ Нельзя сменить аватарку
* ❌ Нельзя изменить данные пользователя
# Google
* ❌ Нельзя сменить аватарку
* ✔️ Можно изменить данные пользователя
# YouTube
* ❌ Нельзя сменить аватарку
* ❌ Нельзя изменить данные пользователя
# Microsoft
* ❌ Нельзя сменить аватарку
* ✔️ Можно изменить данные пользователя
# Instagram
### API доступно только для бизнес аккаунтов


*//////////////
* EpicGames
* Riot
* Reddit
* Spotify
* Twitch
* X (Twitter)
* Xbox

* Yandex