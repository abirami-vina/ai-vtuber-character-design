# How to Prepare an AI VTuber Character Design for a Live2D Artist

>  Explore how to turn an AI VTuber character design into a clear Live2D handoff, using a character I made in PixAI and the note I would send my artist.

<img width="1672" height="941" alt="Anime VTuber in a morning-glory yukata with a glass wind-chime earring, beside panels showing her concept sketch, layered parts and Live2D rig mesh, with the title AI VTuber Concept to Live2D Handoff." src="https://github.com/user-attachments/assets/49818280-6b88-4a8f-9055-015885168504" />

*I turned Suzu's AI VTuber character design into everything a Live2D artist would need to bring her to life.*

When a VTuber, a streamer who appears as an animated character instead of on camera, turns their head on stream, their hair may shift and reveal parts that aren't obvious at first glance in the original concept, such as an ear or the side of their neck.

Someone has to draw those parts. Many VTuber models use Live2D to make a flat drawing move. An illustrator draws the character in separate pieces, such as the hair, eyes and mouth, including areas hidden behind other parts. Then a rigger connects those pieces so the character can move their head and face.

If you're building your VTuber from an AI VTuber character design, your concept image likely won't show those hidden areas. A few extra references alongside it give your illustrator something to work from and make the handoff much easier.

So what should you send them along with your VTuber avatar concept? For a smooth Live2D art handoff, you need three things: the main concept image, a close-up of anything it hides and a short note on how you want those details to move, including anything you'd like the artist to decide.

I tested this with Suzu, a summer VTuber I designed for this article. Her whole look is built around one small detail, a glass wind-chime earring.

<img width="1536" height="2048" alt="Anime VTuber concept of a smiling young woman with long chestnut-brown hair, a morning-glory hair pin and a small glass wind-chime earring, on a sunny wooden veranda" src="https://github.com/user-attachments/assets/e5fcfe1c-19fd-4fd9-aefc-7928995d19b9" />

*Suzu's VTuber avatar concept was made in PixAI, and her whole look is built around a single glass wind-chime earring.*

That earring is also what makes the handoff tricky. Suzu's hair covers her ear and the spot where the earring attaches, so you can't see either in the concept image. When her hair moves during a stream, the artist will need to draw that hidden area too. I made a second image with her hair tucked behind her ear to show what's underneath.

<img width="2000" height="1412" alt="Two close-ups of an anime VTuber's glass wind-chime earring: in the concept her hair hides her ear, and in the Edit Pro version her hair is tucked back to show her ear and a silver hook" src="https://github.com/user-attachments/assets/3291b5dd-eba5-4f33-96c3-4ba28ff162ba" />

*Suzu's hair hides her ear in the concept, so I used PixAI Edit Pro to tuck it back and show a proposed hook for the artist to confirm.*

I made both images on December 4, 2026, in PixAI, an anime-focused AI art platform. I created Suzu with Tsubaki.3, one of PixAI's anime image models, then used PixAI Edit Pro v2.0, its image-editing model, to add her earring and show the area hidden by her hair.

*Disclosure: This article was created in collaboration with PixAI. It also includes my PixAI referral link. If you sign up through it and complete the qualifying steps, we both receive bonus credits, and I may earn extra credits if you top up later. It costs you nothing.*

Let's take a closer look at how I prepared Suzu for a Live2D artist. You don't need drawing skills to follow along, and I'll also show you which details AI couldn't decide for me.

## Choose an AI VTuber Character Design You Can Hand Off

A good AI VTuber character design needs to do more than look pretty. Your illustrator will keep coming back to it while drawing each separate piece of your character, so the important details should be easy to see.

For Suzu, that meant a few things. She faces the viewer, so the illustrator can clearly see her eyes, mouth and face shape. Her hands stay out of the frame, so nothing hides the shape of her hair or outfit. Her colors stay simple, with chestnut brown, cream, light blue and a touch of red. And her glass wind-chime earring, the one detail that makes her recognizable, is easy to spot.

Next, let's walk through the three steps I used to create Suzu in PixAI.

### Step 1: Create Your AI VTuber Character Design in PixAI

If you already have a concept image of your character, you can skip this step. Just check that it shows your character facing the viewer, with nothing blocking the hair or outfit, simple colors and an easy-to-spot signature detail. Otherwise, you can build your AI VTuber character design from scratch with a prompt, as I did with Suzu.

I created her in PixAI's image generator using [Tsubaki.3](https://eap.pixai.art/go/abirami2). I selected Pro mode, a 3:4 aspect ratio, and XL resolution (1232 × 1632 pixels), generated one image at a time, and kept Quality Tag and Prompt Helper turned off.

Each image cost 4,400 credits, PixAI's in-app currency. If you're trying this without a membership, you can use PixAI's [free daily credits](https://blog.pixai.art/en/pixai-pricing-guide-free-credits-membership-and-commercial-use/) to start.

Here's the full prompt I used to create Suzu in Tsubaki.3:

> *"anime illustration, soft semi-realistic anime style, solo, upper body from the chest up, a young woman on a sunny wooden veranda of an old Japanese house, facing the viewer, head tilted slightly, gentle closed-mouth smile, soft relaxed eyes with a warm friendly look, soft green-grey eyes, a small beauty mark under one eye, fair skin, natural face, long softly layered chestnut-brown hair with a subtle morning-glory blue inner hair color near the ends, a small morning-glory flower hair pin on the left side of the image, on the right side of the image smooth strands of her hair fall down over her ear and cover it, cream-white blouse under a light blue kimono-style cardigan, hands out of frame, wooden pillars and a lush green summer garden behind her, warm golden afternoon sunlight, soft warm rim light on her hair, bright natural colors, softly blurred background, character in sharp focus, detailed soft shading"*

I also added the following negative prompt, which is a list of things the model should avoid:

> *"lowres, worst quality, low quality, bad anatomy, explicit, text, watermark, cropped head, other people, chibi, open mouth, teeth, grin, exaggerated expression, messy hair, too many stray hairs, oversaturated, earring, earrings, hat, wind chime, flowers in background, dark, gloomy"*

It took six tries to get her expression right, and I ended up leaving the earring out of the prompt.

<img width="1232" height="1632" alt="Anime illustration of a smiling young woman with long chestnut-brown hair covering her ear on one side, a morning-glory hair pin and a light blue cardigan, on a sunny wooden veranda." src="https://github.com/user-attachments/assets/c073f297-af42-4c4d-81c0-1d72e18b0983" />

*The first version of Suzu's AI VTuber character design came from Tsubaki.3 on my sixth try, with her hair covering one ear as the prompt asked.*

A few parts of the prompt made a noticeable difference. "Facing the viewer" and "hands out of frame" kept her face and outline clear, and "gentle closed-mouth smile" fixed the exaggerated grins from my earlier attempts.

I also described her covered ear as "on the right side of the image" rather than "her left ear." In my first attempt, the earring ended up on the wrong ear, and describing positions from the viewer's side helped avoid that confusion.

In all four attempts that included the earring, Tsubaki.3 drew it on top of her hair, never under it. That's why I left it out of the prompt altogether. In one early attempt, Tsubaki.3 even drew it as a full-size wind chime floating in front of her. So I focused on getting Suzu's face, hair and outfit right first, and added the earring in the next step.

If you're creating your own VTuber, you can try changing the hair, eyes, outfit and setting, but keep the framing instructions, since they help the artist see the features they'll work from. For an accessory hidden under hair or clothing, describe what's covering it and add the accessory in a separate edit.

### Step 2: Add Your VTuber's Signature Accessory with PixAI Edit Pro

I could have generated Suzu again with the earring in the prompt, but that might have changed other parts of her appearance too. I wanted to keep her design intact and add only the accessory. So I used [Edit Pro](https://blog.pixai.art/en/pixai-edit-pro-ai-image-editor/), PixAI's image-editing model.

To do so, you can start by uploading your image as a reference, which Edit Pro uses as the starting point. Then you describe what you want changed in plain words. It makes those changes while keeping the rest of the image the same.

Edit Pro is available on the same PixAI image generation page I used to create Suzu. Open the Model panel on the right and select PixAI Edit Pro v2.0. Then click the small image box at the top of the prompt box and add your character. Edit Pro refers to this image as "Image 1" in your prompt.

Next, open the Settings tab. I selected PNG, 2K resolution, a 3:4 aspect ratio and Standard quality. Check the aspect ratio before you generate, as it may not match your original image. Mine was set to 3:5, so I changed it. At 2K, the edit cost 10,000 credits (it showed 8,000 at 1K), and the result came back at 1680 × 2240 pixels.

Here's the instruction I gave Edit Pro to add the earring under her hair:

> *"In Image 1, add one small earring to her ear on the right side of the image, under her hair. The earring is a tiny clear glass wind-chime bell, about the size of a fingertip, painted with small blue morning-glory flowers, hanging from a short thin red cord, with a small narrow white paper strip dangling below the bell. Her hair stays in front of the earring and covers the top of the bell, so only the bottom of the glass bell and the paper strip show below the hair near her jaw. Keep her face, expression, eyes, hair, hair pin, clothes, lighting, and background exactly the same."*

<img width="2000" height="1155" alt="PixAI result page showing Suzu with her new glass wind-chime earring, with the edit prompt, the PixAI Edit Pro v2.0 model and the 1680 × 2240 size marked" src="https://github.com/user-attachments/assets/13374f9e-60f2-462e-9d67-2d83754e4b95" />

*Edit Pro v2.0 added Suzu's wind-chime earring from my prompt and returned the image at 1680 × 2240 pixels, with the rest of her design unchanged.*

The result got most of the details right. The earring had a tiny clear bell decorated with two blue morning glories, a red cord and a white paper strip. Suzu's face, hairpin, outfit, and the veranda behind her also stayed consistent with the original.

But Edit Pro missed one part of my instruction. I wanted her hair to cover the top of the bell, so only its lower part and the paper strip would show. Instead, only the red cord disappears under her hair, and the whole bell hangs in view. I kept this version as Suzu's concept anyway. Her ear and the spot where the earring attaches are still hidden, and that's the part her illustrator will need help with later.

You can use the same approach for other accessories, too. Describe their size, color and position from the viewer's perspective. Then finish with a clear instruction to keep everything else the same, listing the features you don't want the model to change.

### Step 3: Mark the Fixed Details in Your VTuber Character Design

Your Live2D artist will redraw your character from scratch, so small details can change if you don't point them out. Before handing over your VTuber avatar concept, it’s a good idea to make a list of the features that must stay the same and anything the artist needs to check before drawing.

<img width="2000" height="1460" alt="Anime VTuber concept of Suzu next to close-ups of her hair pin, beauty mark, outfit, glass wind-chime earring, hidden ear and blue-tipped hair, with a five-color palette below." src="https://github.com/user-attachments/assets/c730c2d5-c6a1-43be-8346-b9f1943eb79a" />

*I marked five fixed details in Suzu's VTuber character design, added a palette sampled from the concept and flagged her hidden ear for the artist to confirm.*

Here's a closer look at the five details I marked as fixed for Suzu, since the artist should match each one exactly:

- **Hair pin:** She wears one morning-glory pin on the left side of the image. It's the only flower in her design, so the artist shouldn't add another one or move it to the other side.

- **Beauty mark:** A single small mark sits under her eye on the right side of the image. It's easy to overlook, but it's one of the details that make her face recognizable.

- **Hair color:** Her hair is chestnut brown, with blue inner color showing only near the ends. The blue should remain a subtle accent rather than spreading through the rest of her hair.

- **Outfit:** A cream blouse sits under a light blue cardigan. I kept the outfit simple so it doesn't compete with her signature earring.

- **Earring:** One glass wind chime with blue morning glories, a red cord and a paper strip hangs on the right side of the image only. Her other ear stays bare.

I also added a color palette using shades sampled directly from the image. This gives the artist specific colors to work with rather than relying on descriptions like "chestnut brown" or "light blue."

One detail couldn't be marked as fixed, though. Suzu's concept doesn't show her ear or how the earring attaches, so I labeled it "confirm" on the sheet. Before drawing that area, the illustrator will need a separate reference, which I'll show you how to make in a bit.

You can do the same for your own VTuber character design. A short written list works just as well as an annotated sheet. Name each detail, specify its position from the viewer's perspective, and mark anything hidden in the concept as something to confirm. If you also want multiple views and expressions, you can build a [consistent OC or VTuber character sheet](https://blog.pixai.art/en/oc-vtuber-character-sheet-generation-guide-building-a-consistent-ai-character-with-pixai/) with PixAI.

### Preview Your VTuber Character Design as a Debut Visual

Before commissioning your Live2D model, you can get an idea of how your character might look on stream. PixAI's [VTuber Generator](https://pixai.art/ai-tools/vtuber) turns a single character image into a streamer debut visual. Upload your character, enter their name and the language for the chat messages, then click Generate.

<img width="1294" height="984" alt="PixAI's AI VTuber Generator page with an anime character image uploaded, the character's name and English chat language entered in the text box, and an 8,000-credit Generate button " src="https://github.com/user-attachments/assets/63c1b9bc-1930-4693-bf65-e5ed2d6ca228" />

*I uploaded Suzu's concept to PixAI's VTuber Generator and entered her name and English as the chat language before clicking Generate.*

For Suzu, the generator placed her inside a phone-style livestream screen. It added her name, a LIVE badge, and English chat messages, while her hairpin, beauty mark, and earring stayed intact.

<img width="2000" height="1376" alt="An anime VTuber concept image next to the same character on a phone-style livestream screen with her name, a LIVE badge and English chat messages" src="https://github.com/user-attachments/assets/5adf3864-3577-4482-b1ec-bf357f13b06d" />

*PixAI's VTuber Generator turned Suzu's concept into a livestream-style debut visual and kept her hairpin, beauty mark and earring.*

The generator costs 8,000 credits and produces a still image, not a moving VTuber model. But it's a quick way to preview your character in a streaming setup before moving on to the Live2D process.

## What Your VTuber Avatar Concept Doesn't Show

Like any AI VTuber character design, Suzu's concept only shows one pose. It gives a Live2D artist most of what they need, but one area is still missing. Her hair completely covers her ear, so the artist can't see its shape or how the earring attaches. Without another reference, they'd have to guess.

### Show What the Hair Hides

To show what's hidden by Suzu's hair, I made another edit that moves her hair behind her ear and adds a small silver hook for the earring.

I used Edit Pro with the same settings as in Step 2. This time, I uploaded Suzu's concept with the earring as Image 1, so the edit would start from her final design.

<img width="1997" height="974" alt="PixAI Edit Pro screen with Suzu's concept image attached, a prompt asking to tuck her hair behind her ear and show a silver earring hook, and the 2K resolution, 3:4 aspect ratio and Standard quality settings marked." src="https://github.com/user-attachments/assets/f885fe93-3586-4416-902c-252d3581638d" />

*I loaded Suzu's finished concept into Edit Pro with my detail-view prompt and kept the same 2K settings I used in Step 2.*

Here's the prompt I used to tuck her hair back and show how the earring attaches:

> *"In Image 1, tuck the long strands of hair on the right side of the image behind her ear so that her ear is fully visible. Show how the wind-chime earring attaches: a small thin silver hook through her earlobe, with the red cord tied to the bottom of the hook. Keep the glass bell, the blue morning-glory flowers, the red cord, and the white paper strip exactly the same. Keep her face, expression, eyes, hair color, hair pin, clothes, lighting, and background exactly the same."*

The first sentence tells Edit Pro what to move so the ear becomes visible. The second adds a possible way to attach the earring. I hadn't decided how Suzu's earring should attach, so I went with a simple silver hook the artist could change. The last two sentences list the details I wanted to preserve, from the earring itself to her face and background.

The same approach works for other hidden details. Describe what might be underneath the hair or clothing, even if you haven't finalized the design. That gives your artist something specific to review during the Live2D art handoff, rather than leaving them to fill in the missing parts themselves.

### Check What the Edit Changed

Once Edit Pro returned the image, I compared it with Suzu's original concept. Her face, hair pin, beauty mark, outfit and colors all matched, and the bell stayed at roughly the same height. But the edit also changed a few things around the earring.

<img width="1228" height="980" alt="Four before-and-after close-ups of an anime VTuber's wind-chime earring, comparing the concept with the Edit Pro detail view: a full ear drawn under tucked hair, a proposed silver hook, a slightly larger bell and paper strip, and a missing strand of hair." src="https://github.com/user-attachments/assets/092a419d-5a2b-4f2f-b1fa-ed6d3d25ae33" />

*Edit Pro made four changes in the detail view, but only the ear and the proposed hook were ones I asked for.*

Two of the changes were the ones I asked for. The full ear gives the artist something to work from when drawing what's under her hair. The silver hook is only a proposal, since the concept never showed how the earring attaches, so I marked it for the artist to confirm.

The other two I didn't ask for. The bell and paper strip came back slightly larger, so the concept is still the one to follow for their size. And the strand of hair that crossed the paper strip is gone, which makes sense once her hair is tucked back. The concept still shows how her hair should fall at rest.

### Describe How It Should Move

Your concept image shows your character standing still, but a Live2D model needs to move. The rigger needs to know which parts should stay in place and which should respond to movement. For Suzu, that's especially important because her earring is meant to move like a real wind chime.

<img width="2000" height="1151" alt="Two close-ups of an anime VTuber's glass wind-chime earring, one at rest with hair covering the ear and one with arrows showing the bell swaying from a silver hook and the paper strip fluttering" src="https://github.com/user-attachments/assets/b435df6b-2466-49f8-981e-2783c486da78" />

*Suzu's earring should hang still under her hair at rest, then sway from the hook once her hair moves aside.*

When Suzu turns her head, her hair should move first, revealing her ear. The hook stays attached to her earlobe and acts as the pivot. The glass bell swings gently from it, while the paper strip flutters separately, slightly behind the bell, like a real wind chime catching a breeze.

### Write Your Live2D Handoff Note

Once your images are ready, write a short note to go with them. It doesn't need to be formal. It just needs to tell your artist what to keep, what's still open and how things should move. Here's what I'd send with Suzu's images:

> *Hi! I've attached Suzu's concept and a close-up of her ear. Please follow the concept for her face, hair, outfit and colors. In the image, her hair pin is on the left, and her beauty mark and earring are on the right. Please keep the earring at the size shown in the concept, since the close-up makes it a little bigger.*
>
> *Her hair hides her ear in the concept, so the close-up is just my guess at what's underneath. The silver hook is only a suggestion, and I'm open to other ideas. When her hair moves, I'd love the bell to swing and the paper strip to flutter.*
>
> *A few questions: Who will prepare the layered artwork? Will the bell and paper strip need their own parts to move like that? And will you need to draw the hair behind her ear?*

To write your own, swap in your character's details and keep it short. If you haven't decided something yet, just say so.

## What Suzu Cost in PixAI Credits

The biggest share of my credits went into getting Suzu's look right, not into the Live2D art handoff itself.

Finding the right version of Suzu took six tries with Tsubaki.3, costing 26,400 credits. The two Edit Pro edits, one for the earring and another for the detail view, used 20,000 credits. The VTuber Generator preview added another 8,000. That brought the total to 54,400 credits.

I also made the layouts, including the fixed-details sheet and comparison cards, in Claude using my PixAI images, so they didn't cost any extra credits. You can make similar ones in any design or slide tool, such as Canva or Google Slides. Place your concept and detail view side by side, add short labels, and use an eyedropper tool to pick colors from the image for your palette.

Looking back, I could have saved credits by leaving the earring out of the initial prompt. Four of my six attempts went into getting that accessory right, even though Edit Pro added it in a single edit.

If you'd like some extra credits for your own tests and you're new to PixAI, you can sign up through my [invitation link](https://pixai.art/referral?refCode=QCZS8EZS&utm_source=referral&ref_entry=bonus_quest&ref_platform=web&share_copy_id=SC-EN-LINK-T4). After signing up, verify your email if you used one, claim the Daily Reward on two different days and create your first image or video.

Within 24 hours of completing the last step, we each receive 50,000 credits. I also get 10% back in credits on any top-ups you make later. You can find the remaining details in the [full referral terms](https://blog.pixai.art/en/pixai-referral-program/).

## The Three Stages of a Live2D Art Handoff

With Suzu's concept, detail view and handoff note ready, I have everything to send her illustrator. But that's only the first stage. Before Suzu is ready to go live, her artwork passes through two more stages, often handled by different people.

<img width="2000" height="970" alt="Three-stage diagram of a Live2D VTuber handoff, showing an anime girl concept reference, separated artwork as layer cards for hair, ear and earring, and a rigged model with an arrow showing the earring swinging." src="https://github.com/user-attachments/assets/56ce9a1d-9252-4316-83f9-7c09000c85b7" />

*Suzu's Live2D art handoff moves from concept reference to layered art to a rigged model, though the layer cards only illustrate the idea, not a real PSD.*

Here's what each stage involves and what to check before your art moves to the next one:

- **Concept reference:** Your VTuber avatar concept, detail view and handoff note go to the illustrator. This is your last chance to confirm the fixed details and any proposed design choices before redrawing starts.

- **Separated artwork (layered PSD):** The illustrator redraws your character in a Photoshop file, with each moving part on its own layer. Live2D's [official production flow](https://docs.live2d.com/en/cubism-editor-manual/workflow/) also includes drawing the parts that only appear when the character moves, so confirm that hidden areas and moving accessories each get their own layer.

- **Rigged model:** The rigger imports the PSD into Live2D and sets up how each part moves. Check the result against the movement you described in your handoff note.

<img width="2200" height="950" alt="Table of the three stages of a Live2D VTuber handoff: concept reference from you to the illustrator, separated artwork as a layered PSD from the illustrator to the rigger, and a rigged Live2D model from the rigger back to you, with what to confirm at each stage" src="https://github.com/user-attachments/assets/30972956-7373-4029-9b34-857642a5d374" />

*Who Works With Each Stage of a Live2D Art Handoff, and What to Confirm Before It Moves On*

One person may handle both the artwork and rigging, or the work may be split between two people. That's why your handoff note should ask who will prepare the layered PSD, since the parts that need separate layers depend on the movements you want.

Another factor to keep in mind is that a full commission involves more than the details your handoff note covers, such as how you'll use the model and which files you'll receive. PixAI's [Live2D commission checklist](https://blog.pixai.art/en/vtuber-live2d-commission/) covers those too, with a template you can share with your artist and rigger.

## AI VTuber Character Design FAQ

Here are quick answers to common questions about preparing a VTuber avatar concept for a Live2D art handoff:

- **Can I send an AI-generated VTuber concept to an artist?** Yes, but tell them upfront that the concept is AI-generated. Some artists are happy to work from AI references, while others don't accept them. Check their commission terms before sending anything.

- **What should I show if hair covers an accessory?** Make a separate detail view with the hair moved aside so the artist can see what's underneath. Mark anything the concept doesn't show, such as the hook on Suzu's earring, as something to confirm, even if you included it in your edit prompt.

- **When should I discuss the layered PSD with my rigger?** Before the illustrator starts drawing. Ask your rigger which parts need separate layers, then pass those requirements to the illustrator along with your concept.

- **Can I send the VTuber Generator image to my artist instead of the concept?** I wouldn't. Suzu's debut visual placed her in a dim room with warm string lights, which changed how her hair and outfit colors looked. Keep it as a preview for yourself, and send the concept image and palette as the references for your artist to match.

## How Much of a Live2D Art Handoff Can AI Handle?

PixAI did more of the work than I expected. It took Suzu from a rough idea to an AI VTuber character design I'd be happy to send to an artist, and Edit Pro made it much easier to show what her hair was hiding. Without that detail view, I would have had to describe her hidden ear in words and hope the artist pictured it the same way.

But the images didn't tell me which changes to keep and which to question. Deciding what stays fixed, what is only a suggestion and how the earring should move was still my job. The artist and rigger will redraw and rebuild the model, so they need a clear reference and instructions from you.

Before commissioning your own model, review your VTuber avatar concept from the artist's point of view. List the details that must stay the same, show anything hidden by the hair or outfit, and mark the parts that still need confirmation.

Got a character you've been dreaming up? Turn them into an AI VTuber character design in [PixAI](https://eap.pixai.art/go/abirami), then go hunting for the ear, earring or stray strand your illustrator will need to see.
