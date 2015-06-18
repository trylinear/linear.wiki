# Social Setup

## Facebook

### Registering the Application

- Go to <https://developers.facebook.com/apps/>.
- Click **+ Add a New App**.
![](http://i.imgur.com/ykqj4lB.jpg)
- Select **Website** from the dialog.
![](http://i.imgur.com/mHUOYM6.jpg)
- Click **Skip and Create App ID**.
![](http://i.imgur.com/6sNLWPR.jpg)
- Type the name of your website, select a category and then click **Create App ID**.
![](http://i.imgur.com/lfvZmyp.jpg)
- From the App Dashboard select **Settings** from the sidebar.
![](http://i.imgur.com/iD0Y4jD.jpg)
![](http://i.imgur.com/GAPhkzg.jpg)
- Add a contact email (this is required for the application to go public).
![](http://i.imgur.com/tAdRzuE.jpg)
- Click **+ Add Platform**
- Select **Website** from the dialog.
![](http://i.imgur.com/HVWrNO3.jpg)
- Type in the website URL Linear will be hosted at.
![](http://i.imgur.com/DrllLb4.jpg)
- Click **Save Changes**.
- Select **Status & Review** from the sidebar.
![](http://i.imgur.com/bZ8cwuM.jpg)
- Click the toggle button in the header and then hit **Confirm**.
![](http://i.imgur.com/5qZ6MWZ.jpg)
![](http://i.imgur.com/t7kxHIP.jpg)

### Setting up with Linear

- Open **Setting** and copy the **App ID** and **App Secret** to either your `.env` file or settings on Heroku.
![](http://i.imgur.com/tAdRzuE.jpg)

## Google

<https://developers.google.com/identity/sign-in/web/devconsole-project>

## Twitter

### Registering the Application

- Go to <https://apps.twitter.com>.
- Click **Create New App**.
![](http://i.imgur.com/mdNjfmG.jpg)
- Type the name, description and the website URL Linear will be hosted at. Make sure to also fill out the callback input with the website URL ending in `/login/twitter/callback/`. Agree to the **Developer Agreement** by checking off **Yes, I agree** and click **Create your Twitter Application**.
![](http://i.imgur.com/sxS959N.jpg)
![](http://i.imgur.com/uXnzpOC.jpg)
- Open **Settings** and check off **Allow this application to be used to [Sign in With Twitter](https://dev.twitter.com/docs/auth/sign-twitter)** and click **Update Settings**.
![](http://i.imgur.com/s4DSR99.jpg)

### Setting up with Linear

- Open **Keys and Access Tokens** and copy the **API Key** and **API Secret** to either your `.env` file or settings on Heroku.
![](http://i.imgur.com/YhTQCKu.jpg)