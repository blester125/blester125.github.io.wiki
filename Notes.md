# Adding publications

Currently my publication section is built dynamically on the fly when loading the page. This is done by reading the `references/references.json` file. Each publication in json list listed there is processed, including fetching the associated bibtex file and getting live citation counts from Semantic Scholar. The results are then used to automatically generate the publication listing. The process of adding a new publication is as follows.

 * Add a new `pub-name.bib` to the `references` folder
 * Add an entry to `references.json` with information about this reference. We duplicate a lot of information here because we have extra fields like code, slides, and poster links that we don't want to appear in the bibtex (which is why we don't parse that directly).
 * Refresh the page.

# Citation Counts

## Semantic Scholar Live citation counts.

If you want to use live citation counts from semantic scholar for a publication, set the following in `references.json`

1. `semantic_scholar_id` :: The 40 character hex string that identifies the publication, can be found at the end of the semantic scholar url.
1. `citation_count` :: A backup count that is used if we can't talk to semantic scholar.
1. `fallback_citation_count_date` :: The last date that `citation_count` was updated.

This will handle getting live citation counts from semantic scholar and handle failure by showing the citation count and data from the other fields.

## I want to control the citation counts

If you want to ignore semantic scholar counts, don't set `semantic_scholar_id` and set `citation_count` directly. You can optionally set `fallback_citation_count_date`

# Adding a blog post

Blog posts should live in the `blog/` folder, each post has it own html page. The navbar and footer should be copied from the `.template` files.

As the number of posts grow the narbar and footer will be replicated across pages so try not to change those too much, you will need to make the changes for each post.

Then create a new entry in the `static/blog.json` folder. A new entry should have the following:

 * `title: str`: The title of the post as it will appear on the index page
 * `month: int`: The month the post was published
 * `year: int`: The year the post was published
 * `tags: List[str]`: Tags associated with the post, these are used to dynamically create a blog index page so try to keep spelling consistant
 * `description: str`: A short description about what the post is about. This is shown on the index page
 * `link: str`: The file name of the blog post. It should be just the file name without the `blog/` prefix.

# Formatting code

I have been using prettier and pre-commit to format my code. First install `pre-commit` with `pip install pre-commit` and then run `pre-commit install` in this git repo. One this happens when you stage a file for commit prettier will be run on it (if prettier knows how to format it (html, js, json, etc). If prettier makes changes the commit will fail, you can add the formatted files with `git add -p` and then re-run you commit command.

## Ignoring sections with prettier

Some things like my Mathjax chunks or the `<pre>` tags shouldn't be touched with prettier so add a comment `<!-- prettier-ignore --> about the outer most tag and pretter will skip formatting it. Sometimes it will move the initial tag which looks weird but you can manually move the formatted block out so match nesting. After that you shouldn't need to touch it again unless you add extra layers of nesting.

## Manually with prettier

`prettier ${file.html} --html-whitespace-sensitivity ignore --write`

by default prettier will break long links to look something like this

```html
<a
  href="my-long-link"
  >My Link Text</a
>
```

But this was breaking syntax highlighting for my editor, using this `--html-whitespace-sensitivity ignore` flag forced the `</a>` onto a single line which fixed it. From an issue it seems like the `\n` between the end of the html text and the tag could cause occasional render differences you be sure to check that prettier didn't mess things up before you push. (probably make a commit before you run prettier so you can role back) **Note** I haven't been running it with the whitespace sensitivity since I setup pre-commit so this point is probably moot.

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