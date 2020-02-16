# Adding publication

Currently my publication section is built dynamically on the fly when loading the page. This is done by reading the `references/index.txt` file. Each file listed there is fetched and parsed with `citation.js`. The results are then used to automatically generate the publication listing. The process of adding a new publication is as follows.

 * Add a new `pub-name.bib` to the `references` folder
 * Add the file name (relative to the `index.txt` file) to the `index.txt` file.
 * Refresh the page.

# Debugging the mobile site

 1. Enable usb debugging via the developer options
 2. Install adb on your dev machine `sudo apt install adb`
 3. Set your usb connection on your phone to PTP.
    1. Click the notification about charging via usb
    2. Find the PTP option and pick that
 4. Open Chrome on your phone
 5. Open Chrome on your machine
 6. Open DevTools in Chrome (F12)
    1. Hamburger Menu
    2. More tools
    3. Remote Debugging
 7. You should see your phone in the devices
    * If your phone has a red status accept the permissions to debug from this machine that will pop up on your phone
 8. Debug, you can launch pages on your phone and they will be emulated on screen and be on your phone
    * I would recommend going to `machine-ip:8000` if you are running your site locally

# Development for Chrome browsers

Chrome aggressively caches so often changes won't show up even if you are hitting `localhost:8000`

 1. Open DevTools (F12)
 2. Pick Network tab
 3. Open settings Gear
 4. Check the Disable Cache button

Now chrome will load each time and your changes will actually be reflected.

# Twitter Cards

Cards are the thing that shows up when you share a website on facebook/twitter. These are controlled with `<meta>` tags in the `<head>` section. What each meta tag controls is specified with the `name` attribute and the value is set with the `content` attribute. Define the following to control the look of the cards.

 * `og:description` This is the sentence that appears in the card.
 * `og:title` This is the title of the card.
 * `og:url` This is the canonical url that the card sends people too, this can be different than the link a user posted that triggers the card.
 * `og:image` This is the image that appears in the card.
 * `twitter:card` This controls the size/layout of the card. I normally set it to `summary_large_image`

https://cards-dev.twitter.com/validator Use this link to see a preview of what your shared link will look like on twitter