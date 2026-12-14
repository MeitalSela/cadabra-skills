# Cadabra AI Skills

> **Make it for real, in two minutes**
>
> 1. [Connect Cadabra AI to Claude or ChatGPT](https://www.livinginmovie.com/guides/cadabra-mcp?lang=en&utm_source=github&utm_medium=readme&utm_campaign=connect). Every skill below is already built in, nothing to install.
> 2. Say what you want: a film, an ad, a talking avatar, a month of posts.
> 3. See the price, say yes. Planning and checking are free, and a failed generation refunds itself.
>
> [Browse every skill with examples](https://www.livinginmovie.com/skills/?utm_source=github&utm_medium=readme&utm_campaign=skills_page) · [Start in the studio](https://www.livinginmovie.com/en/start?utm_source=github&utm_medium=readme&utm_campaign=start) · [See the packs](https://www.livinginmovie.com/buy/ultra?utm_source=github&utm_medium=readme&utm_campaign=packs)


**Skills that make results you can post, not prompts you have to fix.**

Thirty-nine skills for Claude, ChatGPT and Claude Code that run on the [Cadabra AI](https://www.livinginmovie.com) connector: films, viral remakes, micro dramas, music videos, UGC ads, product photoshoots, covers and decks, in Hebrew and English.

| Skill | What it makes |
| --- | --- |
| `cadabra-first-steps` | For anyone new: one question, three ideas made for them, a first result in minutes |
| `cadabra-picture-maker` | Any picture, with the right engine for the job (your face, Hebrew text, a product) |
| `cadabra-video-maker` | Any clip: which video engine to use, and how to turn a picture into a video that moves like it was shot |
| `cadabra-talking-avatar` | Your own face speaking your script, the reading heard before anything is filmed, proof on screen while it talks |
| `cadabra-voice-studio` | Narration, voiceover, character voices and dialogue that sound performed, Hebrew pronounced right |
| `cadabra-own-film` | Your own script or shots, built shot by shot, one look and one cast held, each shot checked before the next |
| `cadabra-fix-my-film` | A finished film that is not good enough: diagnosed free, fixed in the edit, only the broken second retaken |
| `cadabra-recording-to-reels` | A podcast, Zoom or talk turned into scored, captioned reels that open on their hook |
| `cadabra-dub-and-translate` | Dubbing in your own voice, translated subtitles, a market-ready version |
| `cadabra-campaign-launch` | One film into every cut, opening, cover and caption a launch needs |
| `cadabra-family-animation` | An animated family film from your own photos, the character the same in every shot |
| `cadabra-story-and-hooks` | Find the idea and the story for free: five ideas, the one-sentence story with its turn, a first frame that stops the scroll |
| `cadabra-writers-room` | A festival or competition film from idea to shot list: five competing stories judged by four audiences, a twist, specialist passes, shots a juror rewinds and a hostile audit, lean on tokens by default |
| `cadabra-content-month` | A month of posts as a consistent series with fixed slots, built from what already worked |
| `cadabra-brand-and-cast` | One look image, saved characters and a saved style so everything matches |
| `cadabra-photo-magic` | One photo into the viral looks people share: action figure, poster, trading card, stickers |
| `cadabra-ad-angles` | Ads that are truly different from each other, copy that fits each platform, and a test plan with one variable |
| `cadabra-customer-voice` | Hooks and ads written from what real customers say, with how sure each insight is |
| `cadabra-preflight` | Catch the mistakes that waste a render before paying: Ship, Hold or Block |
| `cadabra-faceless-explainer` | Narrated explainers in a drawn style, built in timed blocks, as a repeatable channel |
| `cadabra-virtual-influencer` | An invented character people follow, the same face in every post, honestly labelled AI |
| `cadabra-edit-by-words` | Cut talking footage by the transcript, check every cut, captions that read |
| `cadabra-prompt-craft` | How to write the words an engine obeys: shots, behaviour, references with jobs |
| `cadabra-cinema-craft` | Camera, lens, light, palette and emotion chosen on purpose and held across a film |
| `cadabra-local-business` | A phone photo and a sentence from a local business into a week of posts and one real ad |
| `cadabra-events-and-memories` | Birthday, wedding, memorial and holiday films made with care from real photos |
| `cadabra-publish-safely` | AI label, faces, music, claims and size checked before anything goes public |
| `cadabra-learn-from-results` | Read the numbers, decide what to repeat, change and stop, feed it into the next batch |
| `cadabra-editor-handoff` | Premiere and Final Cut sequences, After Effects by sentence, layers, depth and cut-outs |
| `cadabra-film-director` | A short film, trailer or story reel from one idea to a finished edit |
| `cadabra-viral-remake` | Your own version of a viral video, on its measured rhythm |
| `cadabra-micro-drama` | Vertical drama episodes with a cast that stays the same |
| `cadabra-music-video` | A song (Hebrew sung too) and its clip, cut on the words and the bars |
| `cadabra-ugc-ad` | UGC, testimonial, unboxing, try-on and hook-test ads that read as real |
| `cadabra-product-shoot` | Marketplace main images, a full listing set, lifestyle and ad stills |
| `cadabra-covers-thumbnails` | Reel covers and thumbnails that get the tap |
| `cadabra-deck-and-page` | A deck or a landing page as one HTML file, with your own media |
| `video-xray` | Any video taken apart shot by shot, then remade |
| `cadabra-core` | The house rules every skill follows |

## Why the results are different

Most skills hand the model a better prompt and hope. These run a loop the result has to pass before you see it:

1. **A contract per shot.** Who is in frame and how many, where each one stands at the first frame, what happens in order, what is in whose hand, what the camera does, what must not appear.
2. **The hardest shot first.** The hook, the face, the product, the stunt. If it holds, the rest go out together. If not, one shot was spent learning.
3. **Checked on the frames.** Cadabra reads the rendered frames against the contract (counts, owners, places, the face, the product) before anything is shown to you.
4. **Fixed from the last good second.** A shot that breaks at 3.2 seconds is retaken from 3.1, not paid for again from zero.
5. **Measured, not guessed.** Cut lists, shot lengths, the beat, the hook score and the song's timed lines come from tools that measure the files.

And the money rules: every paid step is priced first and waits for your yes, the cheapest tier proves the idea before the finish, and a failed generation refunds itself.

## Install

**Claude Code:**

```
/plugin marketplace add MeitalSela/cadabra-skills
/plugin install cadabra-skills@cadabra-skills
```

The plugin connects the Cadabra AI connector for you (`https://mcp.livinginmovie.com/mcp`). Sign in once when it asks.

**Claude or ChatGPT (web and app):** add the connector `https://mcp.livinginmovie.com/mcp` ([how](https://www.livinginmovie.com/guides/cadabra-mcp)). The same skills are already built into it: just ask for what you want.

Reading, planning and checking are free. Anything that generates (pictures, video, voice, music, the edit) needs a Cadabra AI package, and every price is shown before it is spent.

---

# הסקילים של Cadabra AI

**סקילים שמוציאים תוצאה שאפשר לפרסם, לא פרומפט שצריך לתקן.**

39 סקילים ל-Claude, ל-ChatGPT ול-Claude Code שעובדים דרך הקונקטור של [Cadabra AI](https://www.livinginmovie.com): סרטים, רימייק לסרטון ויראלי, מיקרו דרמות, קליפים מוזיקליים, פרסומות UGC, צילומי מוצר, קאברים ומצגות, בעברית ובאנגלית.

## למה התוצאות אחרות

1. **חוזה לכל שוט:** מי בפריים וכמה, איפה כל אחד עומד בפריים הראשון, מה קורה לפי הסדר, מה ביד של מי, מה המצלמה עושה ומה אסור שיופיע.
2. **השוט הכי קשה קודם:** ההוק, הפנים, המוצר. אם הוא מחזיק, השאר יוצאים ביחד.
3. **בדיקה על הפריימים:** Cadabra קוראת את הפריימים שיצאו מול החוזה לפני שמשהו מוצג לכם.
4. **תיקון מהשנייה הטובה האחרונה:** שוט שנשבר בשנייה 3.2 מצולם מחדש מ-3.1, ולא משלמים עליו שוב מאפס.
5. **מדידה, לא ניחוש:** חיתוכים, אורכי שוטים, הקצב, ציון ההוק והשורות המתוזמנות של השיר נמדדים מהקבצים עצמם.

כל שלב בתשלום מקבל מחיר לפני ומחכה לאישור שלכם, ויצירה שנכשלה מחזירה את הקרדיטים.

## התקנה

ב-Claude או ב-ChatGPT מוסיפים את הקונקטור `https://mcp.livinginmovie.com/mcp` ([מדריך](https://www.livinginmovie.com/guides/cadabra-mcp)). הסקילים כבר בפנים: פשוט מבקשים מה רוצים.

ב-Claude Code:

```
/plugin marketplace add MeitalSela/cadabra-skills
/plugin install cadabra-skills@cadabra-skills
```

קריאה, תכנון ובדיקה בחינם. כל מה שמייצר (תמונות, וידאו, קול, מוזיקה, עריכה) דורש חבילה ב-Cadabra AI.

MIT License
