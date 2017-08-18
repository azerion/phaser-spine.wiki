## Will you ever upgrade to spine-ts?

It's been a while since I've stopped working on the spine-ts implementation but currently the community is helping me picking it up again. I've set up a [project here on github](https://github.com/orange-games/phaser-spine/projects/1) where you'll be able to track the progress


## How do I scale down the assets so they are more performant on Phaser?

Let's say you need to scale it down to 60% or 0.6 from 100%.

1. On your original PSD file, resize image to 60%.
1. Export to Spine-ready PNGs using the Extend Toolkit Script
1. Export your JSON (100% size).
1. Now that you've got a smaller set of assets in its own directory, it's time to deal with the bone. In the Spine Editor, do [IMPORT DATA] and import the JSON file from step 3.
1. Select your .spine file. Under scale, select 0.6 or 60% to match our asset size.
1. Once it's in, under [IMAGES], select the directory where your smaller exported images are from Step 2.
1. Go to the root, you'll see X and Y scales are set to 0.6. Set these to 1.0 and 1.0.
1. Done! You should now have a skeleton with animations that fit your new image assets.