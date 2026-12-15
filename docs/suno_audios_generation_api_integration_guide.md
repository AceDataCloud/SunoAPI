# Suno Song Generation API Integration Guide

Create songs and edit completed audio with `POST https://api.acedata.cloud/suno/audios`. Start with the [API key steps and asynchronous Quickstart](../README.md#quickstart) to generate a first song, query the same task to completion, and play its returned `audio_url`.

[Public API reference](https://platform.acedata.cloud/documents/suno-audios?lang=en) · [Detailed guide](https://platform.acedata.cloud/documents/suno-audios-integration?lang=en) · [Current pricing](https://platform.acedata.cloud/services/suno?lang=en) · [Key guide](https://platform.acedata.cloud/documents/platform-credential-create?lang=en)

## Model selection

| Model | Recommended use |
| --- | --- |
| `chirp-v6` | Default song generation and editing |
| `chirp-v6-wild` | Experimental styles and arrangements |
| `chirp-v6-mini` | Fast iteration on ideas |
| `chirp-v6.1` | Clearer vocals and more control over the arrangement |
| `chirp-v6.1-wild` | Explore different styles and arrangements |

Omitting `model` defaults to `chirp-v6`. Previous model aliases remain accepted for existing integrations at their previous rates, but are deprecated choices for new integrations. Do not substitute a different model automatically when an operation fails. For `remaster`, omit `model`; its source-based result may also omit the model field.

Simple generation uses `custom: false` and a `prompt` of at most 500 characters. For v6 custom generation, use `custom: true`, lyrics up to 5,000 characters, a style up to 1,000 characters, and a title up to 100 characters. `negative_tags` excludes styles in custom mode or section replacement; keep it concise even though the API sets no fixed character limit.

## Choose V6.1 in the CLI or MCP

Install [`suno-cli`](https://pypi.org/project/suno-cli/), export your General Application key as `ACEDATACLOUD_API_TOKEN`, and run `suno models` to list the available models. For an asynchronous instrumental, submit once:

```bash
suno generate "A piano duet at dawn" --model chirp-v6.1 --instrumental --async --json
```

Save the returned `task_id` and run `suno task "$TASK_ID"` with that ID until the task finishes. To try Wild, use `--model chirp-v6.1-wild` on a new request. In an [MCP client](https://platform.acedata.cloud/documents/suno-mcp?lang=en), pass the same `model` to `suno_generate_music` or `suno_generate_custom_music`. `suno_list_models` lists the available aliases; with the default configuration, omitting `model` selects `chirp-v6`.

## Custom generation

Use the General application API key saved as `ACEDATACLOUD_API_KEY`. This synchronous example uses the request associated with the recorded **Window Lights** results. Keep the task ID if a connection times out rather than immediately generating another song.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/audios \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "action": "generate",
    "model": "chirp-v6",
    "custom": true,
    "title": "Window Lights",
    "style": "Soft acoustic folk, fingerpicked guitar and brushed drums",
    "lyric": "[Verse]\nWindow lights across the bay\nGuide the boats that drift away\n[Chorus]\nBring the morning home to me\nFold the stars into the sea"
  }'
```

Recorded response excerpt; other metadata and billing fields are omitted, not synthesized:

```json
{
  "success": true,
  "task_id": "f87a3222-b5f6-4bc6-8324-1923e8349478",
  "trace_id": "f5490512-610e-4335-947c-fdee98bb415a",
  "data": [
    {
      "id": "3f8c1800-7a96-4a2b-811f-5fee716a9e32",
      "title": "Window Lights",
      "model": "chirp-v6",
      "state": "succeeded",
      "duration": 47.6,
      "audio_url": "https://cdn.acedata2.cloud/suno/3f8c1800-7a96-4a2b-811f-5fee716a9e32.mp3"
    },
    {
      "id": "ebafbeeb-9bdb-4b28-9c03-6a09734ba6df",
      "title": "Window Lights",
      "model": "chirp-v6",
      "state": "succeeded",
      "duration": 43.32,
      "audio_url": "https://cdn.acedata2.cloud/suno/ebafbeeb-9bdb-4b28-9c03-6a09734ba6df.mp3"
    }
  ]
}
```

Listen to both candidates and keep the chosen song's `data[].id` for follow-up operations. That is an `audio_id`, not the generation `task_id`. Song `created_at` is an ISO 8601 timestamp; task timestamps are Unix seconds. `lyric` is metadata, not an audio transcript. Cover fields such as `image_url` and `image_large_url` may be present but are not evidence of finished audio.

Terminal audio URLs preferentially use Ace Data Cloud CDN storage. If persistence fails, a currently usable original media URL may be retained. Download important results promptly; intermediate preview URLs are not persisted.

## Continue generation function

For `extend`, use a completed song's `audio_id`; for `upload_extend`, first [upload authorized audio](suno_upload_api_integration_guide.md) and use the returned `data.audio_id`. Both need `continue_at > 0`, in source seconds. Decimal boundaries such as `30.792` are preserved.

Submit this body to `/suno/audios`, replacing the source ID and interval with your own:

```json
{
  "action": "extend",
  "model": "chirp-v6",
  "audio_id": "YOUR_COMPLETED_AUDIO_ID",
  "continue_at": 30.792,
  "lyric": "[Outro]\nCarry one more light for me\nHome across the quiet sea",
  "async": true
}
```

Poll the returned task ID as in the Quickstart. Listen and check the actual duration before concatenating: an extension may already include the retained beginning and new continuation. If the result is a separate extension segment, or you need to combine multiple extensions explicitly, use `concat` with the selected **extension result's** ID, not the original source or task ID.

## Get the complete song

Submit `{"action":"concat","model":"chirp-v6","audio_id":"YOUR_EXTENSION_AUDIO_ID"}` to `/suno/audios`. The completed `data` contains one whole song. A default `replace_section` result is already a full song and does not need this operation.

## Music reproduction

Use `cover` for a generated source, or `upload_cover` for an uploaded source. Supply `model: "chirp-v6"`, the source `audio_id`, and optionally `prompt` to describe the direction, such as a soft bossa nova reinterpretation. Select the result by listening, not just by comparing lyric metadata.

A private voice created through `/suno/voices` needs a fresh standard upload associated with that same `persona_id`, followed by `upload_cover` with the returned `audio_id` and the same voice ID. Keep voice creation, upload and cover on the same service channel. `vocal_gender` cannot replace a voice ID. See the [private-voice procedure](suno_voices_api_integration_guide.md#cover-a-song-with-a-private-voice).

## Custom singer style generation function

Create a style persona from a completed song using `/suno/persona` with `audio_id` and `name`, optionally `description`. Use its returned `data.persona_id` with `artist_consistency`; a VOX persona uses `artist_consistency_vox`. Both require `persona_id` and may include the source song's `audio_id`. Do not pass an extra persona to `extend` or `upload_extend`. Follow the [persona guide](suno_persona_api_integration_guide.md) or [VOX procedure](suno_vox_api_integration_guide.md) for the corresponding resource type.

## Replace Section

`action: "replace_section"` regenerates a selected interval and joins it back into the source song. `replace_section_result_mode` defaults to `full_song`, returning two complete songs without another `concat` call. This procedure is for `/suno/audios`, not the separate Studio Projects replacement API.

### Prepare the input

- `audio_id`: the complete source song's ID, not its `task_id`. For another edit, use the chosen complete result's `data[].id`.
- `model`: the song generation model, for example `chirp-v6`.
- `lyric`: only the local new lyrics to sing in the selected interval, not the entire song's lyrics.
- `prompt`: the local new lyrics, preferably identical to `lyric`; it is not an inspiration or style description for this action. Existing requests with only local `lyric` and no `prompt` remain usable, but adding `prompt` does not guarantee a successful lyric change.
- `style` and `negative_tags`: optional style description and exclusions.
- `replace_section_start` / `replace_section_end`: decimal seconds in the current source song, with `0 ≤ start < end ≤ source duration`.
- `replace_section_result_mode`: `full_song` (default) for two complete songs, or `candidates` for two uncombined replacement candidates.

Full-song output does not require full-song lyric input. Supplying the entire lyrics can produce an overly long replacement and lengthen the song. Local input also does not guarantee exact lyrics or a fixed duration.

### Submit and retrieve the complete songs

This is a request template, not a recorded result. Replace the placeholder ID and choose the actual interval in your source; the example assumes seconds 30–50 cover these four lines.

```json
{
  "action": "replace_section",
  "audio_id": "YOUR_COMPLETED_AUDIO_ID",
  "model": "chirp-v6",
  "custom": false,
  "instrumental": false,
  "lyric": "晚风吹过安静的街巷\n绿色风筝停在我身旁\n我们沿着河岸轻轻唱\n把今天的故事放心上",
  "prompt": "晚风吹过安静的街巷\n绿色风筝停在我身旁\n我们沿着河岸轻轻唱\n把今天的故事放心上",
  "replace_section_start": 30.0,
  "replace_section_end": 50.0,
  "replace_section_result_mode": "full_song",
  "async": true
}
```

Retain the returned `task_id` and poll `POST /suno/tasks` with `{"action":"retrieve","id":"YOUR_TASK_ID"}`. Wait for `finished_at` and check `response.success`; read the two complete songs' `id`, `audio_url`, and `duration` from `response.data`. Listen to both before choosing one. A successful task does not prove the new lyrics were sung verbatim or the duration matches your expectation.

### Check the result and edit again

1. Listen to the source and use `/suno/timing` to select a complete musical phrase. Do not choose a range from fixed lyric-array indexes or expect a few lines to preserve the rhythm of a longer passage.
2. Keep the new lyrics close to the original interval's line count, syllable count and rhythm. Even a small word change needs listening verification.
3. Check the new words, transitions and complete song duration. `full_song` does not mean equal length: a longer replacement shifts later audio. The request's `duration` field applies only to ordinary generation and cannot lock replacement length.
4. Returned `lyric` is metadata, not an audio transcript. In `full_song` mode it combines complete lyrics when source lyric timing is available, but may be empty otherwise. New words in metadata do not prove they were sung; verify timing against the actual audio, especially edited results.
5. For another edit, use the chosen complete result's ID as `audio_id`, recheck its duration and interval, and supply only the new local lyrics. Do not reuse pre-edit timestamps or pass the previous whole-song `lyric` as local input.

If the completed task still sings old words, omits words or is much longer, check the source ID, interval and local lyrics, then inspect the other result. Polling more often cannot change completed audio. Preserve the `task_id`, source ID, request fields, interval and result audio for support if needed.

### Optional: choose a candidate before concatenating

Use `replace_section_result_mode: "candidates"` only when you want to select a replacement candidate yourself. Candidates may contain context; their duration alone does not establish that they are complete songs. Select a candidate's `data[].id` and call `concat` to obtain a complete song. The default `full_song` output is already concatenated and must not be concatenated again.

## Vocal and instrument separation

`stems` requires `audio_id` and returns vocals and instrumental audio. A successful request costs a standard **0.56 Credits** for both outputs together; failed requests are not charged and discounts follow the actual bill. `all_stems` and `extract_stem` retain their own prices.

## Full track vocal and instrument separation

Use `all_stems` with the completed source `audio_id` for separate instrument tracks. Choose the desired returned track's `data[].id` for [MIDI extraction](suno_midi_api_integration_guide.md); do not send the original full song or the separation task ID to MIDI.

## Other editing operations

All rows use `/suno/audios`. Supply `model: "chirp-v6"` for new generation/editing requests unless the row says to omit it, and replace source IDs with your own completed resources. An async submission still needs same-task polling before the result is usable.

| Action | Required inputs beyond `action` | Procedure |
| --- | --- | --- |
| `underpainting` | `audio_id` | Upload a vocal-only track first, then add accompaniment; optional `underpainting_start` / `underpainting_end` use source seconds. |
| `overpainting` | `audio_id`, `lyric` | Upload instrumental audio first, then add vocals; optional `overpainting_start` / `overpainting_end` use source seconds. |
| `remaster` | `audio_id` | Omit `model`. `variation_category` is `subtle`, `normal` (default), or `high`. The recorded test timed out; inspect the original task rather than assuming success. |
| `mashup` | At least two `mashup_audio_ids` | Combine reference songs, optionally giving a direction in `prompt`. |
| `samples` | `audio_id`, `samples_end` | `samples_start` defaults to 0; require `0 ≤ start < end ≤ source duration`. Decimal seconds are supported. |
| `inspo` | 1–4 publicly accessible authorized `audio_urls` | Whole-reference inspiration, not interval sampling or a cover. Optional `prompt`; `instrumental: true` requests no lyrics. Persona combinations depend on the channel. |
| `add_stem` | `audio_id`, `stem_type` | Add an instrument track; `prompt`, `title` and `style` are optional. |
| `extract_stem` | `audio_id`, `stem_type` | Extract one selected instrument; `audio_format` is optional. |
| `sounds` | `sound`, `sound_type` | Generate a standalone effect; `bpm` and `key` are optional. |
| `adjust_speed` | `audio_id`, `speed_multiplier`, `title` | Change playback speed; `keep_pitch` is optional. |

Use only audio and voices you own or have permission to process. Copyright matches or content moderation may reject requests.

## Custom advanced parameters for generation

`weirdness`, `style_influence` and `audio_weight` range from 0 to 1; zero is valid. The first two affect custom generation, while audio influence needs a relevant reference. Effects depend on the action, mode and model. `vocal_gender` (`f` or `m`) is a preference, not a guarantee. When `custom: true` and `lyric` is absent, `lyric_prompt` can request generated lyrics.

`variety` (`off`, `normal`, `high`, `extra`, `max`) and `max_mode` apply only to `generate` and `add_stem`; other actions reject them. Enhanced `generate` also requires `custom: true`. Standard successful request fees are 1.12 Credits for enhanced generation and 1.344 for enhanced `add_stem`, versus 0.56 and 0.672 respectively without enhanced mode. Check current pricing and the actual bill.

## Controlling track length

`duration` is an integer hint from 10 to 360 seconds, used only by `generate`. It does not impose a hard bound or preserve edited-song length. Results can be shorter than requested and differ between candidates and repeated requests. Read each returned track's actual `duration`; fuller lyrics can help a longer composition, but exact length needs post-processing, not automatic repeated paid generation.

## Audio availability precheck (Beta)

Call authenticated `POST /suno/availability` synchronously before a follow-up operation if you want a precheck. It currently consumes no Credits. Send exactly one valid UUID: `{"audio_id":"YOUR_COMPLETED_AUDIO_ID"}` or, on a voice-capable channel, `{"persona_id":"YOUR_PERSONA_ID"}`. Do not send both, neither, or a task ID. Private resources require the creating application and caller identity.

Read `data.id` and `data.available` directly, without polling this check's diagnostic task ID. `true` is positive evidence at that moment, not a promise that generation will succeed. Only a private cloned voice whose creating account is confirmed offline can return HTTP 200 with `available: false`. Song checks still return only `true`; uncertain resource lookup, unavailable provenance or timeouts return `503 availability_unknown`. An offline creator account for a public style persona is inconclusive rather than proof of persona unavailability. Voice-only requests on song-only channels return 400, as do missing or dual IDs. Reduce frequency on 429. See the [availability guide](https://platform.acedata.cloud/documents/suno-availability-integration?lang=en).

## Asynchronous callback

Use `async: true` for task polling, optionally adding a caller-owned HTTPS `callback_url`. A callback URL also requests asynchronous delivery. Save the original `task_id`, associate callbacks by that ID and handle duplicate deliveries. Callback JSON is the terminal operation response; task queries wrap it in `response`. HTTP 200 on a task query only means the lookup succeeded: wait for `finished_at`, inspect `response.success` and result state, and then use the returned audio URLs. See the [task guide](suno_tasks_api_integration_guide.md).

For streaming, send `Accept: application/x-ndjson`; parse each line as a separate JSON object, not SSE. Progress can have `success: true` while songs are `pending` or `running`. Do not treat preview URLs or cover art as completion. On disconnect, query the original task instead of submitting another generation.

## Errors

Retain `task_id`, `trace_id`, source ID and request fields for support. Downloadable media does not establish that its ID remains available for processing. `suno_processing_unavailable`, `suno_model_unavailable` and `suno_processing_failed` require investigation; they are not instructions to switch models or repeatedly regenerate.

`retryable: false` means not to retry unchanged. If that field is absent, do not infer retry safety from HTTP 500, busy text or a timeout. Correct missing inputs, invalid ranges, moderation or unavailable resources first. After acceptance, a timeout or transport failure leaves the operation uncertain: query the original task. A terminal failure is in `response.error`; query failures and generation failures are distinct. See the [public reference](https://platform.acedata.cloud/documents/suno-audios?lang=en) for the full error schema.
