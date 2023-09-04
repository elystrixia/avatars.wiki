# VK
### Для взаимодействия с api можно использовать vk sdk
* ✔️ Можно сменить аватарку
* ✔️ Можно изменить данные пользователя, но через Standalone
### Авторизация
* Авторизация может быть произведена с помощью 0Auth или VK ID <br>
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
* Для авторизации нужно зарегистрировать Github app или 0auth app. Ссылка с планом создания ниже. <br>
https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app



*//////////////
* Telegram
* Discord
* EpicGames
* Steam
* Instagram
* Riot
* Reddit
* Spotify
* Twitch
* X (Twitter)
* Xbox
* Microsoft
* Google
* YouTube
* Yandex