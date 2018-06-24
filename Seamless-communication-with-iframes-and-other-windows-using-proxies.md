## The Problem

Scripts on a web page are allowed to access a script on another window (e.g. an iframe or a popup/child window) **only if** they are in the [same origin](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy). 

[`window.postMessage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) allows this cross-origin communication to happen. 

To see how most people solve this problem, let's look at an example: A parent window wants to know something from the iframe, say, the user information. 

* Parent window loads and adds a message handler
* iFrame loads and add a message handler
* Parent window sends a message to iframe asking for `userInfo`
* iFrame parses the message 
* iFrame sends a message to parent window. 
* Parent window parses the message
* Parent window processes the `userInfo`

