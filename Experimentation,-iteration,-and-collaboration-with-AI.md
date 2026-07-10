## What got me started

I bought an xTool F1.  I chose it largely because it works well with metal and other materials, and the price wasn't astronomical.  I decided to live with its limitation of 5.9" x 5.9" working area, figuring I could buy the add-on that extends one dimension and/or the add-on for cylindrical work.  I am very pleased with the F1.

I happily learned how to oxidize various types of metal, burn leather, burn wood, engrave basalt and shale, etc.  I consulted AI (mostly Gemini at first because it seemed the most knowledgeable about such activities at the time) to learn about settings, materials (e.g. what is different about the different types of leather, how that affects burning them, and how to treat leather after engraving it).  I found the metal the most rewarding because the material was less variable and therefore easier for managing laser settings.

One day, I asked AI what else I could do with metal, and it suggested coloring it with oxided.  I experimented heating brass (oven wouldn't get hot enough, so I fried it and managed to color the pan about as much as the brass (but not very much).  I got some colors on steel with the IR laser, but I didn't manage to get consistent results, especially since the angle of the laser made a huge difference.  The F1 is a galvo laser which moves the laser beam with mirrors instead of moving the laser, and at the corners a shiny metal surface reflects more of the beam than elsewhere which affected the temperature which affected the oxide layer.

I can't remember exactly how it came up, but one day Gemini suggested that I could anodize titanium, ablate it, and then anodize a second color.  I remember thinking that sounded like alchemy.  I had no idea just how much it would feel like alchemy to me.  I decided to learn how to do this.

## Learning to anodize

Learning about anodizing from Gemini and having several lengthy conversations about appropriate materials, dimensions, and practices, I built a "rig" to use to to dunk my 100mm x 100mm sheets in a solution with a positive voltage on the plate and stainless sheets nearby at ground. Wiki page about the rig.  This rig worked surprisingly well from the beginning, and I have a few ideas for improvement, but I'm still using it withoug modification.

My first attempt to anodize was an almost complete failure, except for what I learned from it.  I had no idea how fast the process should be, and I decided to work in steps to see the different colors.  What I didn't realize was that anodizing depends a lot on metal preparation which I had not done.  Wiki page about surface preparation.  I was trying to anodize mill scale which was doomed from the start.  I got a few interesting results, but spent four hours to get a slightly opalescent disorganized anodization.  Later consultation with AI revealed that the anodizing should go *much* faster than that.

I can't remember the exact sequence, but over the course of a couple of weeks I learned about how to clean off the mill scale, get a good texture on the surface (started using 3m Scotch Brite but landed on sanding with an orbital sander using mesh discs to a fine grit and then roughing the surface with the IR laser for consistency on the first dunk matching later dunks that had been hit by the laser for ablation.  I also learned about the need for circulation in the solution when anodizing high voltages. Without circulation, I got waves of slightly different colors, and the higher voltage oxides were susceptible to damage from lower voltages.  I also learned that bath temperature and surface smoothness have big effects on the color one gets for a given voltage.  Higher temperature lowers the voltage required to achieve a particular color but also results in a weaker oxide layer.  I settled on 63 degrees F.  Likewise, smoother surfaces lower the voltages.  I sanded to 800 grit and blew right past the usable colors at a voltage that should have been fine.  There are many anodized titanium color charts online, some complete with voltages, but they typically don't mention temperature or surface preparation, so my mileage definitely varied.

## Laser settings

From my adventures engraving leather, I had already leared about test grids.  I used grids and repeated experiments to dial in appropriate settings for F1 and anodized oxide.  This took a long time, especially figuring out ablation settings because of the time required to prepare and anodize the metal.  Wiki page about settings.

## Multi color

My first multi color piece was just some SVG files I had bought on Etsy for engraving other materials.  I tried a variety and got pretty good results.  On one of the SVG files, I tried engraving filled then not filled so I could have three colors (background, fill, outline).  This was when I learned that the "L" piece that came with the F1 was too small to reliably position the sheet precisely enough for sucessive ablations, and the image didn't register very well and has a slight "double vision" effect.  So bought a positioning square and drilled holes in it that match up with the threaded holes in the F1 base. That works better, but there's room for improvement with 508 DPI resolution.  In the gallery some of layers of the images are slightly off, and the discrepancies are easiest to see at the edges. 

## Images

At this point, I started wondering if I could do half-tone style color images.  Big conversations with Gemini ensued, and I learned about CMYK, halftones, and why anodizing is different from both.  In collaboration with AI, I realized that what's possible in this world is a mosaic.  Given the extreme precision and fine pitch of the laser, I was hopeful I might be able to dither finely enough to simulate many more colors than dunks by blending the available colors from the dunks.

I discovered cricut SVG files on Etsy that were designed for cutting and stacking layers of colored paper to form images.  The designs were well suited to the anodizing concept, but I was concerned about the effect of re-ablating areas where the designs overlapped, so I went to a lot of trouble (with AI helping me learn Affinity) to subtract each higher layer from the layer below it.  This way, I only ablated any given area once.  This subtraction operation caused a lot of artifacts (stray lines and shapes), and cleaning that up was labor-intensive.  It turns out, I probably didn't need to expend that effort because ablating areas repeatedly on the dithered images seems ok.  But maybe it did matter for the cricut art; the only two I did had no overlap.

I'm a software engineer, but AI is way faster than I am at writing the python scripts we use, and it knows a lot about the vast arrage of modules available in the very righ python world, including some extremely sophisticated image processing tools.  Just finding and learning how to use the image processing modules would have taken me months, but AI got things going in days.  I arbitrarily chose a photo I took of some flowers in Boston Garden and experimented with python analyzing the image and producing layers for colors I could anodize.  I was surprised how readily Gemini latched onto the concept, but the preview image showed that early attempts were clearly not working.  I became a bit obsessed with solving this challenge, and I woke up one night at 4 AM with the inspiration that we could look at this as a "subtractive" process in which we start with a solid-colored sheet and successively remove existing color to add the next one.  I wrote a long prompt for Gemini repeating the new concept several times in different ways.  Gemini responded that it was good idea and made a new script to implement that.  That night was probably the most creative time in this whole project, both for me and for AI.  The concept worked, and I wound up with the "muddy mistake" in the gallery.  What I didn't know was that most of the muddiness was the result of me not knowing how to tweak the balance of the colors and the colors not matching up well the the available palette.  In this time, Gemini and I struggled with XCS because it kept re-dithering my mosaic PNG files which muddled results.  Gemini (correctly, I believe) suggested moving to Lightburn which has settings to unconditionally pass through the PNG file unmodified, but my F1 has a newer firmware version that is incompatible with Lightburn, and the companies haven't produced a fix yet.  I am avoiding downgrading the firmware, hoping they will ship a fix soon.  

I decide to regroup and see what would happen with a hybrid approach mixing SVG shapes with dithered PNGs.  That didn't go well.  I switched gears to different theories of how to calcluate the PNGs (using Claude this time because it seemed to be catching up on the concepts involved in my project), but those always devolved into hand-tweaking a bunch of parameters in the script to try to draw out missing colors and finding that the ajustments had undesirable effects.  You can see some of the not-so-great results in the gallery.  

I decided to go back to the "subtractive" approach and had Claude write a new, more sophisticaed script building on the original one but adding some "back to general principles" (our mantra in this time) ways to adjust the separation to get more successful PNG ablation masks.  Also, I asked Claude to address the "XCS redithering" problem, and it found a combination of PNG parameters and XCS settings that reliably prevent the redithering.  After some refinement of this (working with the proof and _index files the script produces, I decided to also try using AI image generation to make an image that only had colors that I could achieve anodizing titanium.  I was surprised that Nano Banana in Gemini actually understood that and produced the golden dragon image for me which nearly perfectly complied with my "only use hues I can achieve anodizing titanium" request.  I tweaked the image a bit in AI, ran the new separation script on it, and did the five dunks.  The results far exceeded my expectations.

# Refinements and discoveries

I realized I can tell AI to only use a subset of the colors titanium can produce with anodizing.  I made a shiny metal steampunk crank turner image using only three colors: gold/yellos, silver, and brown/bronze.  

I am using Nano Banana 2 now to produce 2048 x 2048 images which more closely matches the number of dots on the 100mm square sheets.  4096 x 4096 didn't make much difference.  Upscaling the image resolution in a separate tool didn't make any difference I could see.

I had Claude add sharpening to the script, and that actually made a very nice improvement.  I may try the dragon with sharpening.

I find that using magenta as an actual color in a main subject doesn't look good (see the darker jungle scene with the bird).  Claude agrees that there is something fundamentally different about magenta that causes this, so now I only use magenta as a blending color, and I am tending to use pink more than magenta.

I tried making the snake image more vibrant by cutting down on the brown and silver and turning up saturation of the colors.  It got more vibrant, but the loss of "depth" actually made the image less appealing.

Having lots of brown/bronze is ok in the right image.

With a lot of AI prompts to adjust green in a photo, I was able to get the photograph of the womand her dogs to have good green.

It's fun making and ajusting silly images using AI, but it's also time-consuming.

Claude can actually "look" at images and make excellent observations about them.  It can analyze an image, the index for it, a manifest file with the settings used, and then make suggestions for changing the image and/or adjusting script parameters to get better results on metal.  At first, Claude was clearly better at this than I, but I have gotten better, and in the past few Claude has endorsed my settings and admitted mine were better.  I was impressed when Claude (Opus 4.8) was resourceful enough to run the separation script itself on the uploaded image to try different settings or the effect of proposed changes to the script.

Cooler bath temperatures and very careful control of all the other variables make more robust anodized layers.  I have done as many as nine dunks without the original green layer suffering appreciably.  

## AI partnership

I have learned a lot about AI prompt engineering and how to leverage strengths of AI and use the right AI for different tasks, sometimes even asking multiple LLMs to get second opinions.

I never would have been able to accomplish this as quickly as I did without my AI collaborators.  With their expert (and only occasionally wrong) information and ideas, it only took me a few months to learn what would have taken years otherwise (unless of course, I managed to find human experts to help me).  But I don't know if I would have stuck with the project if progress had been that much slower.

I was very lucky and am extremely grateful that my interest in all this coincided with AI becoming smart enough to be a great collborator for me.



