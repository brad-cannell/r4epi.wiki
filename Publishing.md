

<!-- This .md file is generated from a .qmd of the same name. Please edit that file -->

After we make changes or additions to the book’s qmd files, we need to
render and publish the book again. This page contains instructions for
doing so.

## Page contents

<!-- If you add new sections, add them to the TOC here -->

- [Rendering](rendering)
- [Publishing to Netlify](publishing-to-netlify)
- [Google Analytics](google-analytics)
- [Broken URLs](broken-urls)

# Rendering

We can render the files by clicking the Render button in RStudio, and
this works well for *previewing* individual chapters. To render the
entire book – especially in multiple formats (e.g., HTML and PDF) at the
same time – type `quarto render` into the terminal.

```` markdown
```{bash}
quarto render
```
````

[Top](#top)

# Publishing to Netlify

This book is published online using [Netlify](https://www.netlify.com/)
— a professional web publishing platform that supports advanced features
such as custom domains, authentication, branch previews, and instant
rollbacks. Quarto provides [detailed documentation for publishing to
Netlify](https://quarto.org/docs/publishing/netlify.html).

We chose Netlify primarily because of issues we encountered with SSL/TLS
certificates when using GitHub Pages, as well as difficulties
configuring the domain alias `www.r4epi.com` for `r4epi.com`.

An added benefit of using Netlify is its **continuous deployment**
feature. Continuous deployment connects a Git repository to a Netlify
site and automatically keeps them in sync. This is typically set up
using the Git provider’s OAuth2 authentication or the Netlify GitHub
App. Once permissions are configured and a repository is linked, Netlify
will automatically run the build command and deploy the updated site
whenever a change is pushed to the Git repository.

Benefits of Netlify’s continuous deployment include:

- Ensures changes are version-controlled before deployment

- Supports easy collaboration through pull/merge requests

- Allows quick edits via GitHub’s web UI, even from a mobile device

- Enables no-code content editing when paired with a CMS

Previously, with GitHub Pages, we needed to run
`quarto publish gh-pages` from the terminal to update the book. With
Netlify’s continuous deployment, this is no longer necessary. After
building the book locally with `quarto render`, Netlify automatically
detects changes and builds the site from the `_book` folder in the
repository.

## Modifying Continuous Deployment Settings in Netlify

1.  Go to the [Netlify R4Epi project
    dashboard](https://app.netlify.com/projects/inspiring-lamarr-72eb9f/overview).

2.  Click `Deploys` tab.

3.  Open `Deploy setings`.

4.  Here, we can link or unlink the GitHub repository and adjust other
    deployment settings.

## Domain and Encryption Management

While Netlify handles the build and deployment, the domain `r4epi.com`
was purchased through [GoDaddy](https://www.godaddy.com/). Any DNS
changes must be made via GoDaddy. Since the site is hosted on Netlify,
the domain’s nameservers in GoDaddy have been pointed to Netlify’s
nameservers. All SSL/TLS certificates for HTTPS encryption are managed
within Netlify.

To manage domain and HTTPS settings in Netlify:

1.  Go to the [Netlify R4Epi project
    dashboard](https://app.netlify.com/projects/inspiring-lamarr-72eb9f/overview).

2.  Click `Domain management`.

3.  Under **Production domains**, we can edit custom domain aliases.

4.  In the **HTTPS** section, we can view or modify encryption
    certificate settings.

[Top](#top)

# Google Analytics

We use [Google Analytics](https://analytics.google.com/) to monitor
traffic to the R4Epi textbook website. This helps us understand how
readers are engaging with the content, which pages are most visited, and
how usage patterns change over time.

There are several steps involved in setting up a Google Analytics
account and creating a new property for the site. However, once the
tracking ID is created, integrating Google Analytics into the textbook
is straightforward.

To enable Google Analytics tracking in the book, we simply added the
following lines to the `_quarto.yml` file:

``` {yaml}
book:
  google-analytics: "G-XXXXXXXXXX"
  cookie-consent: true
```

Where we replaced `G-XXXXXXXXXX` with our actual Google Analytics
Measurement ID (found in `Admin` \> `Data Streams`).

Quarto provides [detailed documentation for adding Google Analytics to
the book](https://quarto.org/docs/publishing/netlify.html), including
options for older versions of Google Analytics (Universal Analytics) and
how to disable tracking for specific audiences.

Once configured, Google Analytics automatically collects site usage
data, and we can view interactive reports and dashboards through the
Google Analytics web interface.

[Top](#top)

# Broken URLs

We’d like to implement some kind of automatic checks for broken links in
the book. There is an open
[issue](https://github.com/quarto-dev/quarto-cli/issues/1319) requesting
an automatic URL checker on Quarto’s GitHub. That GitHub thread also
recommends the [dead link checker
website](https://www.deadlinkchecker.com/website-dead-link-checker.asp)
for doing manual checks. It works, but we would also like to eventually
find a more automated solution. We have an [issue on the R4Epi project
board](https://github.com/orgs/brad-cannell/projects/3/views/4?pane=issue&itemId=33106949)
about this.

For now, just remember to periodically check for broken links using the
[dead link checker
website](https://www.deadlinkchecker.com/website-dead-link-checker.asp).

[Top](#top)
