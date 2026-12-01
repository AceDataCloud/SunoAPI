# Suno WAV API Integration Guide

Export a completed song with `POST /suno/wav` and its `audio_id`, not the generation task ID. Use the [General application key](../README.md#get-an-api-key) and replace the recorded Window Lights song below with your own authorized source.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/wav \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"audio_id":"3f8c1800-7a96-4a2b-811f-5fee716a9e32"}'
```

Recorded terminal response:

```json
{
  "success": true,
  "task_id": "556a496b-6e7a-438d-ad70-f0bf46670118",
  "trace_id": "ecb3e4f9-9821-4963-8dc0-85b868683039",
  "data": [
    {"file_url":"https://cdn.acedata2.cloud/suno/556a496b-6e7a-438d-ad70-f0bf46670118.wav"}
  ]
}
```

Synchronous responses and callbacks return the download URL at `data[0].file_url`. To process in the background, add `async: true` and optionally a caller-owned HTTPS `callback_url`. Poll the **export** task ID until `finished_at` is set and check `response.success`; task-query results wrap the URL at `response.data[0].file_url`. See the [task procedure](suno_tasks_api_integration_guide.md).

Ace Data Cloud CDN storage is preferred for terminal WAV results. If persistence is incomplete, a pre-transfer URL may be retained only after an immediate check confirms that it still downloads a valid WAV file. An expired, inaccessible or invalid file ends in failure or timeout, not a successful invalid URL. Download important results promptly; intermediate preview URLs are not persisted. See the [full WAV guide](https://platform.acedata.cloud/documents/suno-wav-integration?lang=en).
