# YouTube Shorts Production

## Choose a fresh concept and source the news live

- Read the concepts bank before you offer a DoyanBelajar concept and do not repeat a concept already offered, rejected, made or benched.

- Send the concept to the user first when time allows and post an approved concept immediately.

- Auto-pick the next fresh concept when the user does not reply, and never leave a slot empty waiting for a choice.

- Treat the production rules as fixed and change a rule only when the user asks and then confirms he wants it.

- Check X first for real time crypto and business news before you build a BlockTruth or Paloetive Short, and sweep widely across accounts and tags instead of checking only the same few sources.

- Check the live price of every asset named in the story at the slot time from CoinGecko and CoinMarketCap, and recheck it right before you upload when the build took time.

- Take Paloetive YouTube topics from the previous day TikTok posts ranked by views, with the top post as the long form topic and the top three as the Short topics, read through the logged in BlockTruth TikTok session, and never mention the TikTok source inside the video.

- Identify the named subject of the story before you pick any footage, and name the subject as a company, project, person, place, product or event, not as a theme such as crypto or markets.

## Build from a storyboard and dub in Gemini

- Start every automation video from a storyboard table saved as storyboard.md in the video folder with time, narration, footage, keywords, link and licence for each sentence.

- Search for real moving footage first for every sentence and use footage that matches the sentence literally at that second, at 1080p or higher with no large watermark, and reject CC BY-SA material.

- Keep one clip per sentence, do not repeat a clip inside one video, and do not reuse a clip from an earlier video.

- Ban still photos in automation video and use a photo only when the footage truly does not exist after a genuine search, when it shows the exact subject, kept brief, and with the reason and search keywords recorded in storyboard.md, and rewrite a sentence to match footage that exists when neither exists.

- Search for real moving footage of the named subject first, and prefer official footage, the subject in its own setting, a founder or team member on camera, or footage of the named product, factory, store or event.

- Treat generic coin clips, trading screens, stock robots, skylines and other themed stock as filler only, and never let filler stand in for the subject.

- Record the search you ran for real subject footage, and treat a claim that no real footage exists as valid only after that documented search.

- Change the topic when real subject footage is scarce after a genuine search, instead of building the Short from generic footage.

- Put no word by word subtitles and no keyword headline in the middle of narration, and put no chapter cards in a long form video.

- Write the narration in everyday conversational Indonesian that is warm and friendly like people talking, keep the facts accurate, and apply this language rule to YouTube only.

- Dub per channel — voices are locked per channel and NOT interchangeable: DoyanBelajar and BlockTruth use Google Gemini TTS (model gemini-2.5-flash-preview-tts through generativelanguage.googleapis.com generateContent with responseModalities AUDIO, pattern of ~/workspace/doyanbelajar/kurma-video/gemini_tts.py, no temperature parameter); Paloetive uses the system TTS below.

- Use Achird for DoyanBelajar and Fenrir for BlockTruth. For DoyanBelajar prepend the style text in ~/workspace/doyanbelajar/gemini-sample/style.txt verbatim before the narration text.
- **Paloetive does NOT use Gemini** (lugas order 13 Dec 2026): dub Paloetive with Considerate Bell, system TTS avocado_v2:vg_id_f32 through /opt/hatch/bin/tts with --language id, speed 100, no atempo, loudnorm −16 LUFS. Gemini Puck for Paloetive is dormant — do not use it until lugas orders it back. The Belajar Blockchain series (BlockTruth playlist) also stays on Considerate Bell, identical to its aired episodes.

- Never use the gemini-3.8-flash-tts model for dubbing because it reads the style prompt aloud. For DoyanBelajar and BlockTruth never use ElevenLabs, Helio, Ardi or Considerate Bell (retired for those two channels); Considerate Bell remains the active voice for Paloetive and Belajar Blockchain only. Re-dub an older voice build before it airs.

- Treat the Gemini keys as a pool of 15 registered connectors in three families, custom.google-gemini-doyanbelajar-1 to -5, custom.google-gemini-blocktruth-1 to -5 and custom.google-gemini-paloetive-1 to -5, with quota separate per family, and prove the pool size and key state by probing the registered connectors, never from a folder listing and never from one family alone.

- On an HTTP 429 rotate to another key and then to another family starting from a fresh family, pause briefly between rounds because quota recovers in short windows, and continue the queue instead of looping inside an exhausted family.

- Never stop a dubbing queue on one exhausted key or one exhausted family, never infer that the pool shares one quota from a single family, and never ask the user when to retry.

- Report the queue blocked only after all 15 keys return HTTP 429 through a full rotation, name the families you probed and the responses you saw, schedule a catch-up for the slot, and never substitute a retired voice to fill the slot.

- Dub at one uniform speed near 150 words per minute across the whole script, with the tempo coming from the Gemini narration itself, keep pauses natural at commas and periods, and use no atempo or time stretch anywhere in the chain.

- Screen every take for tone against the approved reference sample before you stitch takes together, because per-scene takes drift in register even when the words and tempo pass, and keep the reference samples in ~/workspace/doyanbelajar/voice-samples-13des/ as the comparison point.

- Reject and re-dub any take whose speaking rate is more than 8 percent from the reference take or whose median pitch is more than 15 percent from the reference take, and record the tone filter result for every take in the build note.

- Re-dub a scheduled but unaired video when its tone fails the filter, leave an already aired video alone unless the user orders otherwise, and send voice samples to the user as mp4 video rather than audio alone.

- Make the dubbing plan from scratch for each script and verify every fact against a live source.

- Play White Bat Audio by Karl Casey continuously at about 12 dB below the narration, and do not run any crackle treatment.

## Cut, score and check the finished video before upload

- Cut to the Kamar Film rhythm with a median shot near 5 seconds and a verbal hook over the strongest atmospheric footage in the opening seconds.

- Show the real action actually happening at the second the narration names it, including any comparator subject doing its action.

- Give the named subject at least half of the runtime, put the subject in the opening scene, and use other footage only in sentences that name that other thing.

- Check at least 10 frames spread across the final file before you upload, and count the share of runtime where the named subject is visibly present.

- Hold the upload and report to the user when the subject is below half of the runtime, when the subject is missing from the opening scene, or when a frame shows a competing brand, product or logo that the story does not name.

- Keep the dual watermark on every video, centre 300px at 8 percent opacity plus top left 120px at 720x1280 and about 200px at 1920x1080 at 50 percent opacity, and use no Bang Motion frames.

- Prefer 4K sources, render Shorts at 2160x3840 and long form in 4K when sources allow, and encode H.264 CRF 16 to 18 with one final encode.

- Run ~/workspace/doyanbelajar/tempo_gate.py and ~/workspace/doyanbelajar/voice_coverage_gate.py on the final file before you upload, and put both gate results in the run report.

- Treat a scene outside plus or minus 10 percent of the video median rate as not uploadable, and re-render the off-tempo passage.

- Treat the voice coverage gate as failed when the first word starts after 2.5 seconds, a gap exceeds 3.0 seconds, or the silent tail exceeds 5.0 seconds.

- Decide a marginal gate exception yourself instead of escalating it when your own transcript proves the narration whole to the last sentence, the real subject gate passes, and the only failing sub-check is the marginal measurement artefact class, meaning a bucket ratio no more than about 1.45x from Whisper segmentation or a tempo miss of at most 0.07 words per second after alternative takes are exhausted, then air or schedule the video and report the result.

- Hold the upload absolutely for a hard defect, meaning cut narration, a missing real subject, the wrong voice or a failed tone filter, or defective music or description, and never air a hard defect under the marginal exception rule.

- Derive the duration from the narration and end the video exactly when the narration ends, with no end card or logo only frame, and never hardcode a total duration.

- Before you upload or schedule any video, transcribe the final upload file yourself with Whisper and check that the last sentence of the script is spoken whole.

- Write PARENT_VERIFY.md in the package folder with your own transcript, the last sentence and a PASS verdict, and treat a builder gate PASS log as no evidence on its own.

- Check a 1 fps contact sheet of all scenes against the storyboard, check every frame that carries text for a full fit, and re-render when any text is clipped instead of uploading.

- Work one task at a time in this order: finish the video, verify it whole yourself, then make the thumbnail, then schedule it.

## Thumbnail, title and publish

- Keep thumbnail text short at most 3 lines, open a loop with a question or the phenomenon only, and use a real photo of the subject with big DoyanTekno font text in all caps and a thick black outline, first line white and hook line yellow.

- Keep thumbnail text at least 7 percent from every edge and simulate the PC grid crop before you install any thumbnail, and re-render when any text is clipped on the PC grid instead of uploading.

- Compare the cover side by side with the channel grid before you install any thumbnail including a replacement, reject the same photo or the same moment, and include proof of the check.

- Use the title name people know, not the local name, when the two differ.

- Upload a READY package as a scheduled post at its slot time as soon as it is ready, and let the slot job verify it aired.

- Put no credit in the description and no credit on screen, with no photo credit, no video credit, no data source and no narration credit line, and write the description as a summary plus hashtags plus the backsound music line only.

- Check Studio Content and the slot log before you upload, never upload a duplicate title, and never upload a video the user deleted or stopped.

- Check the previous slot Short after a new Short uploads and delete it at once when it has fewer than 20 views for DoyanBelajar or fewer than 50 views for BlockTruth or Paloetive, and never delete a long form video under this rule.

- Verify the finished published artifact against its production checklist before you report it done, and confirm the voice is the channel's locked voice (Achird / Fenrir / Considerate Bell as above).

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [X](https://x.com/) for real time news that reaches X before news sites. Carry the story topic and the accounts to check into `browser.browse` and verify the news and its timing there.

- [CoinGecko](https://www.coingecko.com/) for the live price of a named asset. Carry the asset name into `browser.browse` and verify the current price there.

- [CoinMarketCap](https://coinmarketcap.com/) for a second live price check on a named asset. Carry the asset name into `browser.browse` and verify the current price there.

- [YouTube](https://www.youtube.com/) for official footage of the named subject. Carry the subject name and the scene needed into `browser.browse` and verify that the footage shows the subject itself.

## Alternatives for better results

- Rebuild only the broken scene when a correction names one scene and keep the verified scenes unchanged.

- Search the internet for official footage when the first video source is blocked by a sign in wall, instead of holding the slot on one failed download.

- Pick a different angle on the same story when the subject footage covers only part of the script, and rewrite the narration to follow the footage that exists.
