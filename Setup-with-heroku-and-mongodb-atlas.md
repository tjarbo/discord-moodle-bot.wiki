
## 🚀 Start your own bot with Heroku and MongoDB Atlas!

> ⚠️ This article is actually WORK IN PROGRESS! See #82

This article helps you to run your own fmdb on Heroku and MongoDB Atlas. Both products are useful as they are part of [Github's eduction pack.](https://education.github.com/pack/) 🎉 So if you are a student or a pupil make sure, you checked it out! Because than you can run one **Hobby Dyno** for free, what **is necessary for this use case.**

Before you start, follow the steps described here  [here](https://github.com/tjarbo/discord-moodle-bot/wiki/Setup-your-own-bot).

### Preparation

You need
1. an account on [Heroku](https://www.heroku.com)
2. an account on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

### 1. Setup you MongoDB

As this is a little bit more complex, please follow the steps (parts) 1 to 4 of the official ["Get Started with Atlas"](https://docs.atlas.mongodb.com/getting-started) article. After you completed 1 to 4, came back here and continue your setup.

Please note for the single steps:
* *Part 1:* nothing :)
* *Part 2:* nothing :)
* *Part 3:* nothing :)
* *Part 4:* nothing :)

### 2. Get connection string from Atlas

Now it's time to get the connection string you will need for the .env-variable "MONGO_HOST". It will look something like `mongodb+srv://<username>:<password>@clustername.mongodb.net/test?retryWrites=true&w=majority&useNewUrlParser=true&useUnifiedTopology=true`.

1. In the *Clusters* view, click **Connect** for the cluster to which you want to connect.
2. Click **Choose a connection method**.
3. Click **Connect your application**.
4. Select **Node.js** from the *Driver* dropdown.
5. Copy the provided connection string from the **Connection String Only** dialog tab.
 
> Note from [docs.atlas.mongodb.com](https://docs.atlas.mongodb.com/tutorial/connect-to-your-cluster): The connection string displayed in the console uses a placeholder value for the password. Replace that placeholder with the password specified when you created your database user.
>
>If the password contains reserved URI characters, you must escape the characters. For example, if your password is @bc123, you must escape the @ character when specifying the password in the connection string, such as %40bc123. To learn more, see Special characters in connection string password.

### 3. Create a new app on Heroku with just a click

tdb

### ✅ Yeah! 

tbd

> ⚠️ When the fmdb freshly starts, the discord cache will be empty. Maybe as a spam bot protection, the bot is only able to send messages to users it already know. Send the bot a small "test" message to add your admin (discord) account to bots cache.  

