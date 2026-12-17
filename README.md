# openSenseMap-Widget [![Build and deploy](https://github.com/opensensemap/opensensemap-widget/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/opensensemap/opensensemap-widget/actions/workflows/deploy.yml)

This repository contains an embeddable widget for displaying [openSenseMap/](https://opensensemap.org) data.

## Usage
The usage of the widget is super easy and requires just two steps

### Step 1: Find your BoxId
Go to [https://opensensemap.org/](https://opensensemap.org/) and open a Box of your choice. Now copy the last portion of the address bar of your browser. This is your senseBox Id.

### Step 2: Insert HTML into your page
In order to include the widget into your web page, just include the following html into your page at the desired location.

Replace the `YOUR-BOX-ID` in the `src` attribute with the senseBox Id from step 1.
```html
<iframe
  src="https://opensensemap.github.io/opensensemap-widget/iframe.html?senseboxId=YOUR-BOX-ID"
  width="400"
  height="600"
  marginwidth="8" marginheight="8"
  hspace="0" vspace="0"
  frameborder="0"
  scrolling="no"
></iframe>
```
You can play around with the `height` and `width` attributes.

The widget is shown in German or English, depending on the browser language of the visitor. Other languages fall back to English; translations can be added in [app/i18n.js](app/i18n.js).

## Example
[https://opensensemap.github.io/opensensemap-widget/](https://opensensemap.github.io/opensensemap-widget/)

Developed by by [ausDensk](https://github.com/ausDensk) in an internship over two weeks at senseBox.

## Contribution
Requires Node.js 24 or newer (`nvm use` picks up the version from `.nvmrc`) and [Yarn 1](https://classic.yarnpkg.com/). Install the dependencies with `yarn install`.

For local development run: `npm run watch` and open http://localhost:8000/

To build the production version run: `npm run build`

Every push to `main` is built and deployed to GitHub Pages by the [GitHub Actions workflow](.github/workflows/deploy.yml). This requires the Pages source in the repository settings to be set to "GitHub Actions".
