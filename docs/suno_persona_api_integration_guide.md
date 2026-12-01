# Suno Persona API Integration Guide

Create a reusable singer style from a completed song with `POST /suno/persona`. Supply the song UUID as `audio_id` and a `name`; `description` is optional. The input is not an image URL or a generation task ID. Start with the [song generation Quickstart](../README.md#quickstart) if you do not have a source song.

Use the [General application key](../README.md#get-an-api-key). This request uses the recorded Window Lights song; replace its ID with your own authorized source.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/persona \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
    "audio_id":"3f8c1800-7a96-4a2b-811f-5fee716a9e32",
    "name":"Window Lights style",
    "description":"Soft acoustic folk, fingerpicked guitar and brushed drums"
  }'
```

Recorded response:

```json
{
  "success": true,
  "task_id": "e36f2c78-f333-4f84-ad23-a371ff73df6d",
  "data": {"persona_id":"1787f427-02ea-4e5c-8b88-458779881804"}
}
```

Use `data.persona_id` with `/suno/audios`, `action: "artist_consistency"` and an explicit current model such as `chirp-v6`; optionally include the reference song's `audio_id`. For a VOX style, first extract a vocal interval, then create the persona with `vox_audio_id`, the original song ID and the same interval; generate with `artist_consistency_vox`. Follow the [VOX procedure](suno_vox_api_integration_guide.md), rather than treating all persona types as interchangeable.

On channels supporting voice checks, optionally precheck the returned `persona_id` through `/suno/availability` using the creating application and caller identity. `true` is positive evidence, not a generation guarantee; uncertainty is `503 availability_unknown`. See the [availability guide](https://platform.acedata.cloud/documents/suno-availability-integration?lang=en).

`GET /suno/persona` lists personas and `DELETE /suno/persona` deletes records. Both consume no Credits and require no extra billing-exemption header; Bearer authentication remains required. POST creation retains its own [current pricing](https://platform.acedata.cloud/services/suno?lang=en). See the [public Persona reference](https://platform.acedata.cloud/documents/suno-persona?lang=en) for management parameters.
