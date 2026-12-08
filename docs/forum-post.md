<!--
Title:    [Userscript] WaniKani Similar Words Explanation
Category: WaniKani › API And Third-Party Apps
Before posting: replace GREASYFORK_LINK and drop the two screenshots in place of SCREENSHOT_PANEL / SCREENSHOT_REVIEW
(Discourse turns pasted images into ![name|WxH](upload://…)).
-->

> :warning: This is a third-party script/app and is not created by the WaniKani team. By using this, you understand that it can stop working at any time or be discontinued indefinitely.

# WaniKani Similar Words Explanation

**[[ General script installation instructions ](https://community.wanikani.com/t/visual-guide-on-how-to-install-a-userscript/12136)]** :point_left: you need a script manager like Tampermonkey
**[[ Open Framework installation ](https://community.wanikani.com/t/installing-wanikani-open-framework/28549)]**
**[[ Install "Similar Words Explanation" ](GREASYFORK_LINK)]**

WaniKani often teaches two words with almost the same English meaning many levels apart, and never says how they differ: 必要 and 重要, 思う and 考える, 完了 and 終了… I kept pasting pairs into ChatGPT ([this thread](https://community.wanikani.com/t/75998) is where it started), so I brought that into the item info.

## What it does

Under **Meaning** in the item info of any vocab (lessons, reviews after you answer, extra study, vocab pages), it lists the words **you've already learned** that are easy to mix up with the current one. Pick one to three and click **Explain the difference**. You get:

* a one-line gist that contrasts all the words at once, and says so plainly when the real difference is just formality
* a card per word: reading, short gloss, how often you hear it in conversation (●●●○) and its register, a note on its nuance, a true opposite when there is one, 2–3 key expressions and an example sentence. The card title opens the word's WaniKani page.
* one everyday scene that uses every word
* the one trap worth remembering

**Got a review wrong because you typed another word's meaning or reading?** ("early" for 速い.) That word is listed first and already selected, so the explanation is one click away.

## Screenshots

SCREENSHOT_PANEL

SCREENSHOT_REVIEW

## How it finds similar words

* **Shared meanings:** vocab you've started (Apprentice 1+) whose WK meanings, whitelisted alternatives or your own synonyms overlap with the current word's.
* **[Kanji Search](https://community.wanikani.com/t/kanji-search-related-words-and-english-to-japanese-mnemonics/56890) groups:** hand-curated groups of related words, which catch near-synonyms whose English glosses differ (思う / 考える). Thanks, Mark! You can turn this off in Settings.

Up to 8 learned words show up as chips. Strong matches you haven't learned yet follow, with a dashed outline and their level. A dot on a chip means that answer is already cached.

## The LLM part

* **Nothing is sent until you click.** Answers are cached in your browser, so revisiting a pair is instant and free. **Regenerate** asks again.
* **Default: Google Gemini's free tier.** Create a key at [AI Studio](https://aistudio.google.com/apikey) in a project **with no billing account linked**, then open Tampermonkey's menu → WaniKani Similar Words Explanation → Settings and paste it. The default model answers in about 2 seconds.
* Also supported: OpenRouter, a local Ollama, or any OpenAI-compatible endpoint.
* **No key?** The **Ask ChatGPT** button copies the question and opens ChatGPT.

LLMs can be wrong, especially on fine nuance. Treat the answer as a good first explanation, not a dictionary, and please post pairs where it got something wrong: I'll use them to improve the prompt.

## Privacy

Only the compared words' characters, readings, WK meanings and part of speech go to the provider you chose. No mnemonics, no account data. Your API key stays in Tampermonkey's storage and is never logged. No tracking, no server of mine.

## Good to know

* In reviews it only appears after you've answered, so it never spoils the meaning. Its buttons never take focus, so Enter still moves to the next item.
* On Chrome/Edge 138+, Tampermonkey needs **Allow User Scripts** turned on in its extension details (right-click the icon → *Manage extension*), or no script runs at all.

## Version history

* **0.6.1**: first public release

Source and issues on [GitHub](https://github.com/pensiero/wanikani-similar-words-explanation). MIT license. Built on [Item Info Injector](https://greasyfork.org/scripts/430565) by Sinyaven and the [Open Framework](https://community.wanikani.com/t/installing-wanikani-open-framework/28549) by rfindley.

Feedback very welcome!
