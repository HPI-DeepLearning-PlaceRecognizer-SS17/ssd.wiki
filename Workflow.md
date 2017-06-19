# How to work the flickr workflow

Go to `~/flickr-workflow`

1. Download new data with the flickr downloader:
`bash 00-crawl-data.sh <LABEL> <AMOUNT>`. **This script is not yet implemented**

2. Annotate all images using the current SSD
`bash 01-annotate-all.sh <EPOCH>`

3. Prepare Images for SSD
`bash 02-prepare-images.sh`

4. Train the network
`bash 03-train-network.sh`


Inbetween, you might want to edit some of the found boundingboxes.
You can decide whether a bounding box fits with the quick decidr running on http://**SERVER IP**:3010/#!/.

**You might need to recreate the Index before you can start working**

