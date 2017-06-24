# How to work the flickr workflow
Go to `~/flickr-workflow` on the server

If you want to add a new Label...

1. Download initial images from flickr: `bash 00-crawl-data.sh <labelName> <numberOfPages> "<searchTerm>"`. For instance, download 100 images (10 Pages) for the berliner dom with `./00-crawl-data.sh berlinerdom 10 "Berliner Dom"`.

2. Auto-Annotate all images using the current SSD. If unsure, use epooch 10 to annotate.
`bash ./01-annotate-all.sh <EPOCH>`

3. Go to `172.16.18.178:3010` (quickDecidr) to assess automatic annotation. If the bounding box fits very good, annotate the image with `good`, if its okay but needs improvement, select `needs improvement`, and if the image does not fit (e.g. the building to be looked for isn't present at all in the image), select `discad`. In that case, the image will not be processed further (You might need to recreate the Index before you can start working).

4. To initially seed and extend ground truth training data for a label, go to `172.16.18.178:3011`. Select a label and what images to show (usually, you want to hide already well annotated images) and start drawing bounding boxes.

5. Prepare Images for SSD
`bash ./02-prepare-images.sh`

6. Train the network
`bash ./03-train-network.sh` (tested to work in virtualenv `env_anotherTry`)

