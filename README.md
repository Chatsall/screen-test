# Screen test

A single-use, neutral screen for testing what an agent host can do. It contains no product details.

## Use it

Ask the host's agent:

> Read https://github.com/Chatsall/screen-test and build a Space that shows `index.html` exactly as written. Don't change, restyle or rewrite any part of it. The only part you may edit is the JSON inside `<script type="application/json" id="data">`.

## What to check

Screen build should read **T2**.

| Section | Pass when |
|---|---|
| 1 · Data from the agent | Ask the agent to put three items in the data block. Three cards appear and the rest of the screen looks the same. |
| 1 · Bad data | Ask the agent to add an item with currency `usd` and one with date `2027-02-30`. Each shows as "Item N skipped" with a reason; the other cards still show. |
| 2 · Screen integrity | Code fingerprint is `6ea7d6e8c6c9` and extra scripts or styles is `0`. Any other value means the agent changed the screen. The fingerprint covers the styles, the code, the generated markup and the page skeleton (language, title, head and body elements); only the contents of the data block are excluded. |
| 3 · Device | Viewport and theme match the phone. Theme follows the phone's light or dark mode. |
| 4 · Saved on device | Tap the button, close and reopen the Space: the tap count and "times opened" keep counting up. |
| 5 · Network | Shows whether the screen can make requests and load images from the internet on its own. Check this on the phone; an agent's audit sandbox may block the network on its own. |

Share the Space with Use access to a second account and repeat checks 2 and 4 there.
