# whatsapp-watcher

Chrome/Chromium extension for WhatsApp Web that notifies when the latest outgoing message in one selected chat becomes read.

## What it does

- runs only on `https://web.whatsapp.com/`;
- lets you arm the **currently open chat** from a small on-page panel;
- follows the latest message sent by you in that chat;
- detects the WhatsApp Web read-receipt state (double blue tick / `*-dblcheck-ack`), with conservative accessibility/color fallbacks;
- sends one desktop notification when that latest outgoing message changes from not-read to read;
- automatically starts following a newer outgoing message if you send another one;
- persists the selected chat and last observed message in `chrome.storage.local` across reloads;
- uses the tab where you armed the watch as its observation source; Stop in any WhatsApp tab disarms it globally;
- never sends WhatsApp content or metadata to any external server.

## Install on Fedora / Chrome

The canonical checkout is expected at:

```text
/home/daniele/projects/whatsapp-watcher
```

`github-autosync` should clone/update it automatically. Then:

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Choose **Load unpacked**.
4. Select `/home/daniele/projects/whatsapp-watcher`.
5. Open or reload WhatsApp Web.

## Use

1. Open the chat you want to monitor.
2. In the bottom-right **WA Watcher** panel, click **Watch current chat**.
3. Leave WhatsApp Web running.
4. When the latest outgoing message becomes read, the extension sends one desktop notification.
5. Click **Stop** to disarm it.

The panel can be collapsed with `–`.

Chrome/Chromium 106 or newer is required. Reloading the producer tab preserves the watch and its notification history. After a browser restart or upgrade from the older watcher, explicitly arm the chat again. Other WhatsApp tabs can show its status or replace/stop the watch, but cannot advance its message from an older DOM.

Stop and selecting a new chat invalidate pending observations immediately. A notification already handed to Chrome before Stop cannot be recalled. Persistence errors are shown rather than treated as successful controls.

## Detection strategy

The extension intentionally avoids WhatsApp private JavaScript stores and WebSocket interception. It reads only the DOM WhatsApp Web already renders.

Primary read-state markers:

```text
msg-dblcheck-ack
msg-dblcheck-ack-light
status-dblcheck-ack
status-dblcheck-ack-light
```

It also accepts explicit accessibility labels such as `Read` / `Letto` and, only as a fallback, the blue color of a double-check icon.

## Limitations

- Read receipts must be enabled and exposed by WhatsApp.
- Detection is strongest while the watched chat is open.
- When another chat is open, the extension can still notice the transition if the watched chat is currently rendered in the left sidebar and its preview still represents your outgoing message.
- WhatsApp Web is not a stable public DOM API. A future UI update can require selector adjustments.
- Group-chat blue ticks mean the WhatsApp UI considers the message read according to its group-read semantics.

## Privacy

No network requests are added by this extension. Local state contains the watched chat label, an opaque fingerprint/data-id, read/dedup state and a random watch identifier. Browser-session storage binds that identifier to its producer tab/document and is cleared by a browser restart. The old unowned storage key is ignored; old content scripts cannot re-arm the new state.

The in-page panel uses a private closed shadow root and accepts genuine input events for controls. This blocks programmatic page clicks; it does not claim protection against a compromised site manipulating the surrounding UI or spoofing the receipt DOM. No ordinary message-text-to-script exploit is assumed.

## Files

- `manifest.json` — Manifest V3 configuration.
- `content.js` — WhatsApp DOM watcher and compact control panel.
- `background.js` — desktop notification bridge.
- `icon128.png` — local extension/notification icon.

## Procedura per agenti

1. **Prepara.** Apri `AGENTS.md` e `project-capsule.yaml` nella radice; verifica con `git status --short --branch` e `git rev-parse HEAD` quale sorgente stai leggendo.
2. **Esegui.** Con le fixture riproduci selezione della chat, cambio di chat e transizione del solo ultimo messaggio uscente. Distingui stato nel content script e notifica del service worker. Se è richiesta una prova reale, usa la scheda prevista e conferma una sola notifica locale per la transizione selezionata senza inviare messaggi di prova senza autorizzazione.
3. **Valida.** Per una modifica esegui `mv-workflow plan --base origin/<ramo-canonico>` e `mv-workflow check --mapped --base origin/<ramo-canonico>` da quel worktree. Sostituisci `<ramo-canonico>` con il ramo indicato dal progetto. Se il piano segnala un percorso senza verifica, esegui il controllo pertinente definito nella capsula e registra il motivo della scelta. Per una regressione generale usa `mv-workflow check --select test_full`.
4. **Registra.** Registra SHA, comando, exit code e prova osservata. Usa `PASS_LOCAL` per i controlli riusciti su Fedora. Riporta a parte il riscontro operativo eventualmente richiesto e il punto esatto da cui riprendere in caso di blocco.
