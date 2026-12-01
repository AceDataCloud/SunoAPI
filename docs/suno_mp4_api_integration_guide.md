# Suno MP4 API Integration Guide

Request a video export of a completed song with `POST /suno/mp4` and its `audio_id`, not the generation task ID. Use the [General application key](../README.md#get-an-api-key) and replace the recorded Window Lights source below with your own authorized song.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/mp4 \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"audio_id":"3f8c1800-7a96-4a2b-811f-5fee716a9e32"}'
```

The recorded request was denied; it did **not** produce a playable MP4:

```json
{
  "success": false,
  "task_id": "f9308100-cf48-43d2-9d3c-e523ccd57311",
  "trace_id": "d0683bbb-17a3-4113-ac06-850550931b49",
  "error": {
    "code": "api_error",
    "message": "Music processing was denied. Contact support with the trace ID."
  }
}
```

The documented success field is `data.video_url`, but a task ID alone is not evidence that an export succeeded. With `async: true` or `callback_url`, wait for the original task's `finished_at`, check `response.success`, and only then read `response.data.video_url`. Preserve the trace ID for support after a processing denial; do not loop through new paid submissions. See the [task procedure](suno_tasks_api_integration_guide.md) and [MP4 reference](https://platform.acedata.cloud/documents/suno-mp4?lang=en).
