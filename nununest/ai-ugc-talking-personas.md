# AI UGC "Real-Looking" Talking Accounts — Man + Woman

Based on your 3 videos:
- **@ericdoesecom**: AI UGC ads with Claude + ChatGPT + Higgsfield (Seedance) + CapCut
- **@jonreiter**: Higgsfield **Marketing Studio** (product photo -> AI person wearing/holding it)
- **@jaceaquintero**: AI talking influencer, face on camera, **"AI-generated" label ON**

These are face-on-camera AI people talking about a product, unlike Marco/Luna (faceless try-on).

---

## Persona 1 — MAN: "Dre"

- **Handle ideas:** @dre.finds · @dreshopsdaily · @itsdre.ai
- **Bio:** AI creator 🤖 Men's finds + gift ideas that are actually worth it 👇
- **Sells:** hoodies, joggers, gym stuff, cologne sets, gadgets, gifts for him

**Character JSON (paste into ChatGPT with the product photo):**
```json
{
  "subject": "man, 26, light brown skin, short curly dark hair slightly messy, faint stubble, small acne scar on left cheek, slightly uneven eyebrows",
  "outfit": "plain heather-grey hoodie, thin silver chain",
  "pose": "selfie, holding phone with one hand, holding the product toward camera with the other",
  "setting": "small apartment bedroom, unmade bed behind him, phone charger cable on nightstand, a hoodie thrown on a chair",
  "lighting": "warm lamp light from one side, slightly uneven, a bit of shadow under eyes",
  "camera": "shot on iPhone 15 front camera, vertical 9:16, slight wide-angle distortion, a little grain, not perfectly in focus",
  "mood": "casual, mid-sentence, natural expression, not posed"
}
```

## Persona 2 — WOMAN: "Sofia"

- **Handle ideas:** @sofiafinds.ai · @shopwithsofia · @sofia.tries
- **Bio:** AI creator ✨ Viral TikTok Shop finds, honestly rated 🛍️
- **Sells:** leggings, wide-leg pants, loungewear, beauty tools, cups, gifts for her

**Character JSON:**
```json
{
  "subject": "woman, 24, olive skin, long dark brown hair in a messy claw-clip bun with loose strands, light freckles, tiny blemish on chin, natural brows",
  "outfit": "oversized cream crewneck sweatshirt, small gold hoops",
  "pose": "selfie, phone in one hand, showing the product to camera with the other",
  "setting": "lived-in bedroom, laundry basket in corner, fairy lights slightly crooked on wall, water cup on dresser",
  "lighting": "daylight from a window on one side, soft but uneven",
  "camera": "shot on iPhone 15 front camera, vertical 9:16, slight wide-angle distortion, light grain, small motion blur",
  "mood": "excited but casual, mid-sentence, natural expression"
}
```

The "flaws" (messy hair, scar, unmade bed, uneven light) are what make it look real.

---

## The steps (his method, cleaned up)

**1. Find product.** TikTok Shop Product ranking (free) or Kalodata/FastMoss (paid).
   Pick 4.5★+, 10%+ commission, already selling.

**2. Scripts that sound human (Claude does this part).**
   - Pick 5–10 viral UGC videos in the niche (top sellers' videos on the product page).
   - Get the text (TikTok auto-captions, or ElevenLabs transcribe).
   - Paste them into Claude: "Learn the style (hook, pacing, slang, length). Write 5 new
     15-second scripts for [product]. Don't copy lines. Don't claim personal use."
   - Learn the *style* of many videos. Don't clone one creator's voice word for word.

**3. Make the character image.** ChatGPT -> character JSON above + product photo:
   > Generate a photo from this JSON. The person is holding the product in image 1.
   > Keep the product's exact look, logo and color.

   Save the best one. Reuse it every video so it's the same person.

**4. Scene breakdown.** Paste script + character image into Claude:
   > Break this script into 2–3 shots of 5 seconds each. For each shot give: the spoken
   > line, action, camera, and a Seedance prompt.

**5. Make the video in Higgsfield.**
   - **Option A (talking, best consistency):** Video -> **Seedance 2.5** (or 2.0),
     reference = your character image, 9:16, audio ON, 5–15s.
     Put the spoken line in the prompt in quotes.
   - **Option B (easiest):** **Marketing Studio** -> preset **UGC** or **UGC Virtual Try On**
     -> upload product + avatar -> 12–15s. (This is what @jonreiter shows.)
   - If the voice sounds off: make voice in ElevenLabs, then Higgsfield **Lipsync**.

**6. Edit in CapCut.** Join the clips, speed 1.1x, film grain ~20%, sharpen ~20%,
   auto captions, product link.

**7. Post.** Turn ON the **"AI-generated" label**. Bio says AI creator.
   Schedule with Metricool (you already have it), 1–3 a day.

---

## Sample scripts (ready to use)

**Sofia — high-waisted leggings (15s)**
> "Okay these leggings have almost 30 thousand sales on TikTok Shop and I get why.
> High waist, no see-through when you squat, and they come in like ten colors.
> People in the reviews keep saying they don't roll down. Under twenty bucks.
> Link's right here."

Shots: (1) holds leggings up to camera, hook line. (2) stretches the fabric, points
at waistband. (3) flips to show colors, points down at link.

**Dre — men's hoodie, gift angle (15s)**
> "If you don't know what to get him for Christmas, it's this hoodie.
> Heavy, soft inside, doesn't shrink according to like 35 thousand people who bought it.
> It's on sale right now for Cyber week. I'll leave the link."

Shots: (1) holds hoodie to camera, hook. (2) squeezes fabric, shows inside. (3) points
to link.

Notice: no "I've worn this for months." The AI says what's TRUE (sales, reviews, features).

---

## What I changed from his video, and why

- ❌ His video says make it so "TikTok can't tell it's AI / doesn't flag it as AI."
  **Don't do that.** TikTok requires the AI label on realistic AI people. Hidden AI gets
  videos removed, Shop privileges banned, and commissions held. @jaceaquintero shows
  the AI label and still gets views.
- ❌ Fake testimonials ("this fixed my skin", "I use it every day") from an AI person =
  FTC problem + TikTok Shop violation. Stick to facts, reviews and features.
- ✅ Everything else (scripts, flaws, iPhone look, Seedance, CapCut grain) is fine to use.

## Cost check
- Higgsfield: you have **1,200 credits** (Plus plan). Seedance/Marketing Studio cost more
  per video than Kling 2.6. Test 2–3 videos first and check the credit cost on screen.
- ChatGPT Plus for images. CapCut free works.

---

## Viral products — late Nov 2026 (free trackers, estimates)

| Product | Numbers | Best account |
|---|---|---|
| medicube Zero Pore Pads | ~97k units Nov 16–22; $6.8M/30 days | Sofia (talking) |
| medicube NAD+ EGF Firming Serum | ~84k units Nov 16–22 | Sofia (talking) |
| medicube Body Care Set | $11.6M/30 days (#1 overall) | Sofia (talking) |
| KKPeople Easy-Off bodysuit | ~37k units Nov 16–22 (#1 womenswear) | Luna (try-on) |
| OEAK wireless jelly bra | ~27k units Nov 16–22 | Luna (keep modest) |
| Comfrt Dreamer Blanket | $5.6M/30 days | Dre (gift for him/her) |
| Jackery Explorer 1000 v2 power station | $5.7M/30 days | Dre (gadget/gift) |
| epais Eyelash Growth Serum | top 4 Black Friday week | Sofia (no results claims!) |

Beauty rule: AI person must NOT say "it cleared my skin / my lashes grew." Say what reviews
and the brand say. Health/beauty claims get removed fastest.
