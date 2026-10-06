# Browser Extension

The Loupe browser extension lets you pin comments on any website without adding the SDK to that site. It is a Manifest V3 (MV3) Chrome extension that injects the same widget core as the embedded SDK. This page is a short how-to: it shows you how to build, load and configure the extension. For full steps, see the [how-to guide](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/browser-extension.md). For every permission, menu and stored setting, see the [extension reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/extension.md). For what the extension changes compared with the SDK, see [How the extension differs from the SDK](#how-the-extension-differs-from-the-sdk).

The extension is not on npm and has no store link in this repository. You build it from source and load it unpacked.

## Contents

- [Prerequisites](#prerequisites)
- [Steps](#steps)
- [Context menus](#context-menus)
- [Verify](#verify)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)
- [How the extension differs from the SDK](#how-the-extension-differs-from-the-sdk)

## Prerequisites

- A Chromium-based browser that can load unpacked extensions, such as Chrome.
- Git, and Node.js 24 with npm. Node.js 24 is the version CI uses.
- A **project key** and a **user id**. A *project key* identifies the Loupe project that your comments belong to. A *user id* identifies you as the author of each comment. Loupe does not start without both. For a local trial, use the demo project key `pk_demo_acme` and the demo user id `u_92`. The command `npm run seed` creates that project.
- Optional: a Loupe backend, set as the **API base** URL. Without one, the extension runs in *offline mode*: comments are stored in the reviewed page's own `localStorage`. To use the local server at `http://localhost:8787`, run `npm run seed` and then `npm start` in the repository root, and leave the server running. See [Run the local server and dashboard](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/run-local-server.md).
- If you use a backend: a **user HMAC**. This is HMAC-SHA256 of your user id, keyed with the project secret, as a hex string. Your server computes it. The local server rejects requests without a valid HMAC. For the demo user `u_92`, `npm run seed` prints it on the `demo HMAC` line.

## Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/mohamed-ashraf-elsaed/loupe.git
   ```

   You should see Git create a `loupe` folder.

2. Go to the repository root:

   ```bash
   cd loupe
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

   You should see npm finish with an `added … packages` line.

4. Build all packages, including the extension:

   ```bash
   npm run build
   ```

   You should see the extension build last, ending with `IIFE content.js` and its size, then `⚡️ Build success`. The build writes the file to `packages/extension/content.js`. This is the script that the extension injects into a page. It is a build output and is not committed.

   On a fresh clone, run the full build, not only `npm run build:extension`. The content script bundles `@loupekit/sdk`, which is loaded from its `dist/` folder, and `dist/` folders are not committed. After the first full build, `npm run build:extension` is enough to rebuild the extension.

5. Open `chrome://extensions`.

   You should see the Extensions page.

6. Turn on **Developer mode** in the top-right corner.

   You should see the **Load unpacked** button.

7. Click **Load unpacked**.

   You should see a folder picker.

8. Select the `packages/extension` folder of your clone.

   You should see **Loupe — visual feedback** version 0.14.0 in the list.

9. Open the puzzle-piece (Extensions) menu in the browser toolbar and pin **Loupe — visual feedback**.

   You should see the Loupe icon in the toolbar.

10. Click the Loupe icon in the toolbar.

    You should see the Loupe popup with the fields below and the **Save settings** and **Start Loupe on this tab** buttons.

    ![The Loupe extension popup with Project key pk_demo_acme, User id u_92, Name Sara and API base http://localhost:8787 filled in, an empty User HMAC field showing the hex… placeholder, above the Save settings and Start Loupe on this tab buttons](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/images/extension-popup.png)

11. Fill in the popup:

    | Field | Required | Example | Notes |
    |---|---|---|---|
    | Project key | Yes | `pk_demo_acme` | The key of your Loupe project. |
    | User id | Yes | `u_92` | Your id in that project. |
    | Name | No | `Sara` | Shown on your comments. A blank name becomes `Reviewer`. |
    | API base (optional) | No | `http://localhost:8787` | Leave it blank for offline mode. |
    | User HMAC (optional, from your server) | Yes, for the local server when **API base** is set | `<USER_HMAC>` | Replace `<USER_HMAC>` with the hex value your server computes: HMAC-SHA256 of the user id, keyed with the project secret. For the demo user `u_92`, use the value on the `demo HMAC` line that `npm run seed` printed. |

    You should see your values in the fields.

12. Click **Save settings**.

    You should see "Saved ✓" for about a second and a half.

13. Open the site you want to review, open the popup, and click **Start Loupe on this tab**.

    You should see the popup close and the Loupe panel open with the Inspect tool armed. **Start Loupe on this tab** injects Loupe into the top frame of the tab only, not into iframes.

> **Note:** Each time you rebuild `content.js`, click the reload icon on the **Loupe — visual feedback** card on `chrome://extensions`, then reload the tab you review.

## Context menus

Right-click a page to start Loupe from what is under the pointer. Each menu acts on the frame you right-clicked. If you right-click inside an iframe, Loupe starts in that iframe, not in the top page.

The menu first sends the matching tool to Loupe in that frame. If no copy of Loupe is there to receive it, the menu injects Loupe and opens the matching tool. If Loupe is already running, the menu switches the tool.

| Menu entry | Shown when you right-click | Opens |
|---|---|---|
| Comment on this page | the page or a frame | Inspect |
| Comment on "*selected text*" | selected text | Note (a page note) |
| Comment on this image | an image | Inspect |
| Comment on this video | a video | Inspect |
| Comment on this audio | an audio element | Inspect |
| Comment on this link | a link | Inspect |
| Comment on this field | an editable field | Inspect |
| Show / hide Loupe on this page | the page or a frame | Toggles Loupe for the whole site |

The hide setting is stored per origin, and only for `http` and `https` pages. When you hide a site, Loupe closes on that tab. While a site is hidden, the comment menus do nothing on it, and the page console shows no message. When you show the site again, Loupe is injected again.

## Verify

1. Hover an element on the page.

   You should see the element outlined, with a label of its tag name and, if it has one, its id, such as `button#save`.

2. Click the element and enter a title and a description.

   You should see the **Comment** button become active. It stays disabled until both the title and the description are filled in.

3. Click **Comment**.

   You should see a numbered pin on the element. Open the comment: its screenshot shows the element as it looked in the viewport, with any `data-loupe-redact` areas painted dark.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Start Loupe on this tab** does nothing and the popup stays open, or a context menu does nothing | `content.js` was not built. **Load unpacked** still succeeds without it, because the manifest does not reference it. Only the injection fails. | Run `npm run build` (or `npm run build:extension` after a first full build), then reload the extension on `chrome://extensions`. |
| Nothing appears, and the page console shows `[loupe] Set a project key and user in the extension popup first.` | The project key or the user id is empty. | Fill in both in the popup and click **Save settings**. |
| New settings have no effect on a tab where Loupe is already open | Loupe reads the settings once, when it starts on the page. Starting it again on the same page does nothing while it runs. | Reload the tab, then click **Start Loupe on this tab** again. |
| A context menu does nothing after you saved the settings for the first time | An earlier copy of Loupe that stopped because the settings were missing can stay on the page, and the menu can reach that copy instead of starting a new one. | Reload the page, then use the menu again, or click **Start Loupe on this tab**. |
| **Start Loupe on this tab** or a comment menu does nothing on one site, with no console message | You hid that site with **Show / hide Loupe on this page**. Start and the menus respect the saved hide. | Right-click the page and choose **Show / hide Loupe on this page** again. |
| On a `chrome://` page, an `about:` page or the Chrome Web Store, **Start Loupe on this tab** does nothing and the popup stays open | Chrome does not let extensions script these pages. | Use Loupe on a normal `http` or `https` web page. |
| Part of a large element is missing from its screenshot | The capture covers only the visible viewport. | Scroll the whole element into view before you click it, or use the Region tool on the visible area. |
| Comments do not appear on another device | The API base is blank, so comments are in this browser's `localStorage` for that site. | Set **API base** to your Loupe server and save. |

## Next steps

- [Use the browser extension (how-to guide)](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/how-to/browser-extension.md): the full task with every detail.
- [Browser extension reference](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/reference/extension.md): permissions, menus, messages and stored settings.
- [Authentication](Authentication): how project keys and the user HMAC work.
- [Features](Features): what the widget does once it is running.

## How the extension differs from the SDK

The extension runs the SDK core and changes only how Loupe starts and how it takes screenshots.

| Feature | What it does |
|---|---|
| Real-pixel screenshots | The background service worker calls `chrome.tabs.captureVisibleTab`. This captures the **visible viewport**, not the full page. The content script then crops it to the element (`captureScreenshot`) or to the dragged region (`captureRegion`). Both SDK capture hooks are overridden. |
| Redaction | Before the PNG is made, every element with the `data-loupe-redact` attribute is painted over in solid `#0f0f14`. The hidden pixels are never uploaded. |
| Context menus | Right-click any page to start a comment from what you clicked. See [Context menus](#context-menus). |
| Per-site hide | **Show / hide Loupe on this page** hides Loupe on a whole site (origin). The choice is saved and survives reloads. |
| Recording | Not overridden. The Record tool uses the SDK's default screen recorder. |
