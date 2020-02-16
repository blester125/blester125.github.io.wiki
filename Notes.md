# Adding publications

Currently my publication section is built dynamically on the fly when loading the page. This is done by reading the `references/index.txt` file. Each file listed there is fetched and parsed with `citation.js`. The results are then used to automatically generate the publication listing. The process of adding a new publication is as follows.

 * Add a new `pub-name.bib` to the `references` folder
 * Add the file name (relative to the `index.txt` file) to the `index.txt` file.
 * Refresh the page.

# Creating a math + explanation page.

The main authoring format I use for math heavy blog posts is a side by side presentation where the math is on the left and as you mouse over it the explanation is highlighted and will scroll into view.

The way to do this is as follows:

 * Wrap you math is a `<div class="math">`.
 * Wrap it in a `<div class="math-overflow">`. This should always be done (for mobile) but the wrapping isn't built into the `math` class because we can use this wrapper around sections of math. This lets a single section that needs to scroll do so without making that whole math section scroll able.
 * Write your math in an `\begin{align}` section
 * For each line in the math use a `\cssId{show-line-##}` to add CSS id's to specific lines. The `##` should be a unique number in your document.
   * The placement of these `\cssId` commands is a little finicky you might need to play with it to find where you can add it. For example it can't go right before the `&=` term.
 * Write you explanation in a `<div class="explanation">`
 * Create a `<ul class="explain">` list
 * Add an explanation of the math at line `##` as a `<li id="explain-line##>` element.

# Adding content

Each section of the main page has a skeleton version of the item commented out above the actual content. Copy this down and fill in the sections to add the content to the site. Most sections have the following:

 * A picture which should be saved in the `img/${section}` directory
 * A title
 * A date
 * A summary

# Adding a blog post

Blog posts should live in the `blog/` folder, each post has it own html page. The navbar and footer should be copied from the `.template` files.

As the number of posts grow the narbar and footer will be replicated across pages so try not to change those too much, you will need to make the changes for each post.

# Twitter Cards

Cards are the thing that shows up when you share a website on facebook/twitter. These are controlled with `<meta>` tags in the `<head>` section. What each meta tag controls is specified with the `name` attribute and the value is set with the `content` attribute. Define the following to control the look of the cards.

 * `og:description` This is the sentence that appears in the card.
 * `og:title` This is the title of the card.
 * `og:url` This is the canonical url that the card sends people too, this can be different than the link a user posted that triggers the card.
 * `og:image` This is the image that appears in the card.
 * `twitter:card` This controls the size/layout of the card. I normally set it to `summary_large_image`

https://cards-dev.twitter.com/validator Use this link to see a preview of what your shared link will look like on twitter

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