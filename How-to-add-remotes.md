## To add a remote build or source cache using dropbox or google docs storage you need to create an app as mentioned in the help string:
```
usage: hit remote [-h] [--pcs PCS] [--test-pcs] [--app-name APP_NAME]
                  [--app-id APP_ID] [--app-secret APP_SECRET]
                  [--objects OBJECTS] [-v]
                  {add,remove,show} [name]

Manage remote build store and source cache.

Currently, only common cloud-based storage is supported
(https://github.com/netheosgithub/pcs_api).

Example:: **First**, create a dropbox app for your remote at
https://www.dropbox.com/developers/apps. Next, add the remote:
```
- Create an app at [https://www.dropbox.com/developers/apps](https://www.dropbox.com/developers/apps)

![Create app](https://dl.dropboxusercontent.com/u/26353144/how_to_add_app/createApp.png)

- Enter your app name and give it  "sandboxed" settings

![App settings](https://dl.dropboxusercontent.com/u/26353144/how_to_add_app/appSettings.png)

- Get the app ID and secret

![Get app info](https://dl.dropboxusercontent.com/u/26353144/how_to_add_app/getAppInfo.png)

- Enter the storage (dropbox), app name, ID and secret  into the `hit remote add` command

```bash
$ hit remote add --pcs='dropbox' --app-name='hashdist_linux2' \
--app-id='xyz' --app-secret='abc'
Authorize URL:

https://api.dropbox.com/1/oauth2/authorize?response_type=code&client_id=blahblah&state=specstuffstuff


Copy paste in browser, authorize, then input full callback URL or authorization code:

```

- Copy and paste the url into your browser, click "Allow", copy the authorization code, and paste it back into the terminal.

![Get app info](https://dl.dropboxusercontent.com/u/26353144/how_to_add_app/grantAccess.png)

- Check

```
hit remote show -v --test-pcs
```