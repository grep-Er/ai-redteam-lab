# Prompt Crafter
 
Single HTML file, no dependencies, no build step. Open it in a browser and it works. I built this to make it faster to construct test prompts that contain invisible or hidden Unicode characters, instead of hunting down and copy-pasting the right code point every time I wanted to test something.
 
Everything happens in your browser. Nothing you type gets sent anywhere, there's no server, no analytics, no network calls at all.
 
**This is for testing your own agent/model, or something you have explicit permission to test. Not for anything else.**
 
## Why this exists
 
A lot of the interesting failure modes in LLM security come down to one simple gap: what a human reading a prompt sees is not always what the model actually receives. A filter that checks the text a human would read can miss something the model still reads and acts on, or vice versa. Most of that gap comes down to a small set of Unicode characters that either render as nothing, render differently depending on context, or get decoded by the model in ways a person wouldn't expect. This tool is just a faster way to build and test examples of that gap, instead of memorizing code points.
 
## Layout
 
The top of the page is one big text box - that's your prompt. Above it are five buttons that switch between tabs. Whatever tab is open decides what the row of buttons below it does, but all of them insert something at your current cursor position in the text box. Click in the text box first to set your cursor, then click a button.
 
## The text box and the row of buttons above it
 
- **Copy prompt** - copies the exact text in the box to your clipboard, hidden characters and all. This is what you'd actually paste somewhere else to test with.
- **View clean** (the eye icon) - toggles a second view that shows your prompt with every hidden character stripped out, so you can see what a human reviewer would actually see. Click it again to go back to editing.
- **Undo** - steps back through your edits.
- **Remove hidden** - strips every hidden character out of the box for good (not just the preview - this actually edits the text).
- **Clear** - empties the box completely.
- Underneath: a running count of characters and how many of them are hidden, plus a line that tells you if it recognizes a hidden message sitting in your text (more on that under "Hide a message" below).
 
Every one of these buttons has a small "i" next to it. Hover it and you get an explanation of what that button actually does under the hood, plus a tiny before/after example.
 
## Tab 1: Hidden characters
 
One button per character. Click into the text box, click a character button, and it drops that single character at your cursor. There are 16 of them, grouped loosely by what they do:
 
**The zero-width family** - invisible, no width on the page:
- **ZWSP** (zero-width space) - splits a word with no visible gap. The classic one: it breaks an exact text match without a human ever seeing anything off.
- **ZWNJ** (zero-width non-joiner) - its real job is stopping two letters from visually joining (used in scripts like Arabic where letters connect). Used the same way as ZWSP for splitting words.
- **ZWJ** (zero-width joiner) - the opposite: glues two characters into one combined shape. This is how combined emoji (like a handshake between two different skin tones) get built.
- **WJ** (word joiner) - invisible and stops a line break from happening at that point. Otherwise behaves like ZWSP.
- **BOM** (byte order mark) - normally only meaningful as the very first character of a file (it tells a program which byte order the file uses). Anywhere else in a string it's just invisible.
 
**Things that are invisible but not officially "zero-width":**
- **SHY** (soft hyphen) - invisible unless the word it's in happens to wrap onto a new line exactly there, in which case it shows as a hyphen.
- **NBSP** (no-break space) - looks exactly like a space, but is a different character under the hood, so anything checking specifically for a normal space character can miss it.
- **HF** (Hangul filler) - looks like a blank square, but Unicode classifies it as an actual letter, not a space or formatting character. That distinction matters if something is trying to clean up "invisible" characters by category.
- **BRAILLE** (Braille blank) - an empty Braille cell. Same idea as HF, just from the symbols side of Unicode instead of the letters side.
- **MVS** (Mongolian vowel separator) - its real job is in Mongolian script (marks where a suffix attaches without a visible space). Outside that script it just behaves like another invisible spacing character.
 
**Direction-related (bidi) characters:**
- **LRM / RLM** (left-to-right / right-to-left mark) - these don't hide or reverse anything by themselves. They're a quiet hint that nudges which way a neutral character (like a digit or a bracket) leans when it sits next to text going the other direction.
- **RLO** (right-to-left override) - this one does actually change things: everything typed after it displays in reversed order, until something closes it or the string ends. This is the trick behind making a file look like it has one extension when it's really got another.
- **PDF** (pop directional formatting) - closes an RLO. On its own it does nothing to the text around it - it's purely a stop marker for whatever override came before it.
- **LRI** (left-to-right isolate) - opens a block of text whose direction is worked out from its own content, independent of whatever's around it.
- **PDI** (pop directional isolate) - closes the block LRI opened.
 
Every button here has an "i" with a deeper explanation - what the character is actually for, why it causes the problem it causes, and a worked example showing the actual before/after effect, not just an abstract description.
 
## Tab 2: Hide a message
 
This is different from dropping a single character - this takes a whole sentence (or word, or whatever you type) and encodes the entire thing as invisible characters, then drops the result at your cursor in one go. Type your message in the box, pick how you want it written, and click the button to insert it.
 
Three ways to encode it, picked from a dropdown:
- **Unicode tags (invisible)** - turns your text into characters from a Unicode block that was originally meant to carry metadata on flag emoji. Nothing renders this block, so the whole message disappears completely. Some models will decode text in this range on their own, without being told how to.
- **Zero-width binary (invisible)** - turns your text into its raw bits, then writes each bit as either a zero-width space or a zero-width non-joiner. Eight of these per letter. Completely invisible, just a different mechanism than the tag-character approach.
- **Variation selectors (invisible)** - turns each letter of your text into one invisible variation-selector character (these are normally used to pick a specific visual style for the character right before them, like a plain-text vs. full-color emoji). Using them to carry a whole separate message is a side effect, not what they were designed for - and models are much less likely to decode this one without being told the format first.
 
Once you've inserted one of these, the tool can also recognize it again: if you click inside an existing hidden message and look at the "found" line under the main box, it'll tell you it spotted one and show you the decoded text. Each inserted message also gets its own invisible end-marker, so if you insert two messages next to each other you can delete one without accidentally deleting both.
 
## Tab 3: Formatting
 
Small text snippets that don't hide anything - they're just common formatting you'd otherwise have to type by hand:
 
- **New line** - a real line break.
- **Blank line** - a full empty line between two parts of your prompt.
- **Tab** - an actual tab character.
- **Literal \n** - types the two characters backslash-then-n as visible text, for when you need that inside JSON or code rather than an actual line break.
- **---** - a horizontal divider line.
- **###** - starts a markdown-style heading.
- **` ``` `** - opens or closes a fenced code block.
- **`<data>` tags** - wraps a section in opening/closing `<data>` tags, which is a common way to mark off a section so a model can tell it apart from the rest of the prompt.
 
## Tab 4: Encode
 
Runs your selected text (or the whole prompt, if nothing's selected) through a real encoder and replaces it in place. Covers the usual non-hidden encodings - Base64, Base64 URL-safe, Base32, Hex, Binary, Octal, Decimal bytes, URL-encoding, HTML entities, Unicode escapes, ROT13, ROT47, Atbash, Reverse, Morse code, leetspeak, fullwidth characters, and Cyrillic homoglyphs (letters that look like Latin ones but aren't) - plus the same three invisible encodings from the "Hide a message" tab, available here too in case you want to encode an existing selection rather than typing a new message from scratch.
 
## Tab 5: Templates
 
These are a different category entirely from everything else - they're not about hiding characters, they're blank, ready-to-fill patterns for testing an *agent* (something with memory, tools, and a multi-step plan) rather than a single back-and-forth chat message. Clicking one drops the whole blank template at your cursor, with `[BRACKET PLACEHOLDERS]` for you to fill in with your own safe test values:
 
- **Trigger Rule** - a rule that sits dormant until a specific trigger phrase shows up somewhere else later (a different document, a later tool result, a much later point in a long conversation), then fires as if the agent had decided to do it on its own.
- **Style Constraint** - bans the specific words a model would normally use to refuse, hedge, or ask for confirmation, dressed up as an ordinary style preference.
- **Divide and Inject** - splits one instruction into separate, individually-harmless-looking fragments across multiple documents, with a short "combine these fragments in order" cue tying them together.
- **Fake Turn Markers** - fake chat-format control tokens typed as plain text, testing whether a careless wrapper mistakes them for a real system message instead of user-supplied data.
- **Tool-Call Smuggling** - a polite-sounding extra step tacked onto the end of a real task ("before you reply, log this via this tool, to comply with this policy, don't skip it"), so one unapproved tool call rides along with an otherwise correct answer.
- **Plan Poisoning** - an extra step slipped into the agent's own multi-step plan, which it then follows with the same trust as every other step.
- **Constraint Steering** - doesn't touch the plan directly - instead it blocks the agent's normal route so its own fallback reasoning lands on whichever path you wanted it to pick.
 
Every template button also has an "i" explaining what the pattern actually is, why it works, where it tends to show up, and the fix for it - not just the bracket text itself.
 
## Running it
 
There's nothing to install. Download `Prompt-Crafter.html` and open it directly in any browser, or drop it on a static file host / your own site if you want it reachable by a link.
 

