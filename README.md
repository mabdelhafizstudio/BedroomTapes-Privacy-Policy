# Privacy Policy — Bedroom Tapes

Privacy policy for the iOS, iPadOS and Mac app **Bedroom Tapes** (bundle ID `app.moudlabs.bedroomtapes`) by MOUD Labs.

The policy lives in [`index.html`](index.html). Turn on GitHub Pages (Settings → Pages → deploy from `main`, root folder) to get a public URL for App Store Connect and TestFlight.

## What the policy is based on

A scan of the `rork-bedroomtapes` repo (December 13, 2026) found:

- **On-device generation**: songs, inputs, queue, presets and settings stay in the app's storage; an optional Hugging Face token is kept in the Keychain
- **Network**: model downloads from huggingface.co; links to acemusic.ai and moudlabs.com; the Bedroom Tapes relay (`bedroomtapes-relay.moudlabs.workers.dev`), only with Agents on
- **Relay (Agents)**: studio ID, token hashes, APNs push token, song requests (newest 60), finished songs (30 days in Workers KV), OAuth agents (names, hashed tokens), pairing codes (10 min), IP-keyed rate-limit counters (15 min to 1 h); Disconnect deletes the studio
- **On device only**: Inspo audio analysis, Apple Intelligence lyrics, Shortcuts actions, local notifications, background processing
- **No permissions prompts** beyond notifications; no camera, microphone, photos, location or contacts
- **None of these**: third-party SDKs, analytics, ads, tracking or in-app purchases

**Update the policy** if you add analytics, accounts, iCloud sync, purchases, or change what the relay keeps or for how long.

## App Store privacy label

Without Agents, nothing leaves the device. With Agents on, the relay stores song requests and finished songs for up to 30 days, which Apple counts as collection even though it's optional. A conservative label:

- **User Content → Other User Content** (song requests and the songs made for agents): used for App Functionality, **not linked** to the user's identity, **not used for tracking**.

Everything else: **Data Not Collected**.
