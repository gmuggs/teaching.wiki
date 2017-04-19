## Overview
[Pageflow](http://pageflow.io/en/) is an open source software for Multimedia Storytelling, jointly developed with the West German Broadcasting Corporation „WDR“. The aim was to design a responsive tool for digital journalism, that empowers anyone to transform video content, images, audio and text into immersive visual stories and digital reports in full screen.

We created our own installation at http://reports.apps.eigenmaps.com. Login details will be provided in class.

## Adding content

Our pageflow installation allows for the inclusion of iframes. We can use this mechanism to include tableau charts in pageflow pages. To do so, you have to upload your tableau chart to [Tableau Public](https://public.tableau.com/en-us/s/) - a [short tutorial](http://onlinehelp.tableau.com/current/pro/desktop/en-us/publish_workbooks_tableaupublic.html) on how to do this.

Once you have uploaded your worksheet, go to https://public.tableau.com/en-us/s/, select your profile and click on the worksheet you want to include in Pageflow. Btw., going to the [Gallery](https://public.tableau.com/en-us/s/gallery) and check out some of the cool charts/infographics, e.g., [Banksy art around the world](https://public.tableau.com/en-us/s/gallery/banksy-graffiti-around-world).

For this public worksheet, what you need is its URL found under the Share link as follows:
[[https://github.com/gmuggs/teaching/raw/master/files/images/Pageflow_tableau_link.png]]

While this link is mostly what you need, some parameters are missing such that only the visualization is shown in the iframe and not the entire page on tableau public. Following the discussion on a [tableau knowledgebase page](http://kb.tableau.com/articles/howto/embedding-tableau-public-views-in-iframes) change the link as follows:

Link you get from Share link:
`https://public.tableau.com/views/CrimeinDC_0/Crimecapitamap?:embed=y&:display_count=yes`

Replace with: 
`https://public.tableau.com/views/CrimeinDC_0/Crimecapitamap?:showVizHome=no&:embed=true`

This is the link that you will in pageflow as follows IFRAME URL:

[[https://github.com/gmuggs/teaching/raw/master/files/images/Pageflow_iframes.png]]

## Content types

Of the types of content that the hosted version of pageflow provides ([check here](http://pageflow.io/en/features/)), not all are available in our installation.
Of the ones shown in the figure below, Video and Background-Video are not working (require some video codecs that we did not install. Use Embedded Video instead.

[[https://github.com/gmuggs/teaching/raw/master/files/images/Pageflow_content_types.png]]

## Example pages

- A sample project using Tableau iframes can be found here http://reports.apps.eigenmaps.com/dieter-test
- A nice project discusses [big data and digital disobedience](http://pageflow.ericmülling.de/research#8593)
