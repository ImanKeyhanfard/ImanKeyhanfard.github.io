# Legacy Worker note

The file `worker/ai-editorial-assistant.js` is an older prototype and is not the current CMS Quick Publish backend. For the current News & Articles and Portfolio Projects pre-save workflow, deploy `workers/ai-content-worker.js` instead and follow `workers/README.md`.

Configure `OPENAI_API_KEY` as a Cloudflare Worker secret and keep it server-side. Do not paste the key into the CMS, browser storage, GitHub, or chat. The current Worker must be deployed separately in Cloudflare; changing this repository does not deploy or update the live Worker.
