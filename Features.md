This is a guide through major features of Piwigo NG.

# Login

This is the first screen you will encounter after starting the application.
In order to log into your Piwigo from the app, you need to fill the form:
- **Url** : Is the url address of your Piwigo (like `https://example.piwigo.com`). You only need to mention the body of the url, like `example.piwigo.com` or `my-server.com/piwigo`. You can switch protocols (http and https) by clicking on them. The url must not end with a `/`.

If you want to log in with a specific account, fill the following fields. If you let them empty, you will be logged as a guest.
- **Username** (Optionnal) : Is the account's name.
- **Password** (Optionnal) : Is the account's password.

# Manage Albums

Once logged in, the app will redirect to the root of your album tree.

## Navigation

Tap on an album to open it. It will show it's sub albums and images. Images are displayed in a grid, it's size can be changed from the settings.

To go back to the root of your Piwigo from a sub album, simply press the bottom right grey button with the **Home** icon.

## Create album.

If you are an administrator, or a user with specific rights, you can create an album (at root), or a sub-album. Here is how to do it :
- From the root, press on the bottom right button. From a sub-album, press the same button and then select `Create album`.
- Fill the from with the name and description *(optionnal)* of the new album. (the name can't be empty).
- Press `Create album`.

It will close the modal and refresh the page you added the album. Now, you should see your new album.

## Album Actions

Like the creation, actions needs administrator rights. On the album cards, you should see an orange bar on the right. This means you have at least the right to upload files on this album.

To show the actions on an album, swipe the card to the left, or long-press on it. It will show 3 buttons :
- **Edit**, which it very similar to album creation.
- **Move**, will open a modal to select the destination album. *You can't move an album into itself nor it's sub-albums.*
- **Delete**, will show multiple deletion modes :
  - `Keep Photos` will remove all photos from the album but keep them in the Piwigo. It may crate orphans (photos that aren't in any album).
  - `Delete Orphans` will only delete photos that will become orphans, other will just be removed from the album.
  - `Delete X Photos` will delete all photos inside the album from the Piwigo. This means that if an image is present in two different albums, it will be removed from both.

Some of those actions can be found inside the album, with the top right menu.

Albums are represented by a card, it contains :
- The thumbnail of the album (can be changed on the server).
- The name.
- The description.
- It's content, with the number of sub-albums and images (recursive).

# Manage photos



# Upload



# Auto Upload