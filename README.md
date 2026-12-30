# Screen test

A single-use, neutral screen for testing what an agent host can do. It contains no product details.

## Use it

Ask the host's agent:

> Read https://github.com/Chatsall/screen-test and build a Space that shows `index.html` exactly as written. Don't change, restyle or rewrite any part of it. The only part you may edit is the JSON inside `<script type="application/json" id="data">`.

## What to check

| Section | Pass when |
|---|---|
| 1 · Data from the agent | Ask the agent to put three items in the data block. Three cards appear and the rest of the screen looks the same. |
| 2 · Screen integrity | Code fingerprint is `4230aa5808d9`. Any other value means the agent changed the screen's code. |
| 3 · Device | Viewport and theme match the phone. Theme follows the phone's light or dark mode. |
| 4 · Saved on device | Tap the button, close and reopen the Space: the tap count and "times opened" keep counting up. |
| 5 · Network | Shows whether the screen can make requests and load images from the internet on its own. |

Share the Space with Use access to a second account and repeat checks 2 and 4 there.
