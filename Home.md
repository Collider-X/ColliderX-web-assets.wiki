Welcome to the ColliderX-web-assets wiki!

# Guidance on Cleaning up the HTML from Squarespace
* links ending like "researcher/" -> directory researcher + an index.html file inside (with the code)
* links need to run locally e.g. href="/researcher/" won't work but href="./researcher/index.html" will
* it's ok to keep the images and other media from where they are (youtube, sqspace, sounclound etc) for now (later we can move them to Amazon S3, although I tend to trust that Youtube won't go down)
* it is easier to download a page manually (new page or updated one) then fix it locally vs. trying to port updates to a local page
