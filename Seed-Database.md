The first time you run Webhook Buddy locally in your dev environment, your emulator database will be empty. To seed it, do the following:

* Register a new user
* You will be asked to verify your email. An email will not be sent when using the emulator. Instead, a message with a link to verify your email will be printed to the console:

![image](https://user-images.githubusercontent.com/504505/141726864-446e541b-b575-46e7-9119-57de8d029ca4.png)

* Click the link and the Webhook Buddy client will automatically log in
* Create a new endpoint
* Send webhooks to the endpoint URL

At any point when you want to save the state of the database, execute the following:

```
npm run save
```

To stop the emulator:

<kbd>CTRL</kbd>+<kbd>c</kbd>

_Note: any changes to the database after the last save will be lost._
