# How to work the flickr workflow
Go to `~/flickr-workflow` on the server

If you want to add a new Label...

1. Download initial images from flickr: `bash 00-crawl-data.sh <labelName> <numberOfPages> "<searchTerm>"`. For instance, download 100 images (10 Pages) for the berliner dom with `./00-crawl-data.sh berlinerdom 10 "Berliner Dom"`.

2. Annotate all images using the current SSD. If unsure, use epooch 10 to annotate.
`bash 01-annotate-all.sh <EPOCH>`

3. Prepare Images for SSD
`bash 02-prepare-images.sh`

4. Train the network
`bash 03-train-network.sh`


Inbetween, you might want to edit some of the found boundingboxes.
You can decide whether a bounding box fits with the quick decidr running on http://**SERVER IP**:3010/#!/.

**You might need to recreate the Index before you can start working**

