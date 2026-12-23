# prism-ai
AI layer for producing localized, audience-aware content variants with explicit provenance through Prism contracts.

## Target Prism boundary (migration plan)

Under the [canonical Prism ecosystem contract](https://github.com/aiaiaiai-org/prism/blob/master/docs/ecosystem.md), Signal admits external observations and authenticated client requests, and Hub alone routes and orchestrates the components. Prism AI is a processing step: Hub supplies authorized inputs and provenance, AI returns a refined result (including explicit content variants or intermediate speech) to Hub. It does not call Signal, Porter, Publish, or another Prism runtime directly; Hub arranges any formatting, state operations, or downstream delivery. AI output is neither an account authorization nor permission to publish. In the target, AIS owns identity, grants and the publishing credential vault, and only Publish receives publishing material, through Hub, to perform external publication; how that material is handed over is not decided yet. AI never receives publishing credentials. The current speech and Telegram composition described below remains a transitional implementation; this target does not assert that the migration is complete.

## Speech synthesis

Prism owns the model catalog, voice selection, TTS service composition and product limits. The [speech runtime](services/tts/README.md) provides intermediate PCM WAV for authorized clients such as Whisper; prism-porter owns delivery-format conversion (including Ogg/Opus voice). The Telegram workflow and its privacy/consent policy remain in prism-hubot; Telegram transport remains in prism-bot.

The [artificial-intelligence foundation](https://github.com/aiaiaiai-org/artificial-intelligence) owns reusable inference primitives and provider adapters, not Prism's service or its voice catalog. A concrete shared speech seam is not published yet; the local engine is injected and can be replaced without changing the service's policy or transport. No deployment is implied by this change.
