# Suno VOX API Integration Guide

A VOX style persona uses a vocal excerpt from a completed song. Use only audio and voices you are authorized to process, and keep the original song ID throughout the following steps. Use the [General application key](../README.md#get-an-api-key) in each request.

## Extract a vocal interval

`POST /suno/vox` requires `audio_id`, `vocal_start` and `vocal_end`. Times are seconds relative to the original audio, with `0 ≤ vocal_start < vocal_end`; the interval must be **shorter than 30 seconds**. Replace the recorded source and 7–23 second interval with your own song and chosen vocal passage.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/vox \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"audio_id":"3f8c1800-7a96-4a2b-811f-5fee716a9e32","vocal_start":7,"vocal_end":23}'
```

Recorded response excerpt; the temporary `vocal_audio_url` and waveform data are omitted.

```json
{
  "success": true,
  "task_id": "dd48467b-53ea-4fe4-8657-e7dda41dedcb",
  "trace_id": "284da66a-4637-4574-b897-b5a7f61d5399",
  "data": {
    "id": "4527477a-15b9-4278-9bb6-f0aed89559a7",
    "source_clip_id": "3f8c1800-7a96-4a2b-811f-5fee716a9e32",
    "status": "complete",
    "vocal_start_s": 7,
    "vocal_end_s": 23
  }
}
```

Keep `data.id` as `vox_audio_id`, not as the original song ID. For an asynchronous API request, read it from the completed task's `response.data.id` after checking `finished_at` and `response.success`.

## Create the persona

Send the returned VOX ID, the **original** song's `audio_id`, the **same interval**, and a `name` to `/suno/persona`:

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/persona \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "audio_id":"3f8c1800-7a96-4a2b-811f-5fee716a9e32",
    "name":"Window Lights Voice",
    "vox_audio_id":"4527477a-15b9-4278-9bb6-f0aed89559a7",
    "vocal_start":7,
    "vocal_end":23
  }'
```

On success, retain the actual returned `data.persona_id`; no successful creation result for this step is reproduced here. Generate new songs with `/suno/audios`, `action: "artist_consistency_vox"`, `model: "chirp-v6"`, that `persona_id`, and your song inputs. Do not substitute `artist_consistency`, which is the ordinary style-persona workflow. See the [persona guide](suno_persona_api_integration_guide.md) and [full VOX guide](https://platform.acedata.cloud/documents/suno-vox-integration?lang=en).
