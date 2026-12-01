# Suno Tasks API Integration Guide

Use `POST /suno/tasks` to inspect an existing song-generation, export or project task. New users should [submit a generation request first](../README.md#quickstart), then save its `task_id`. Task lookup is not a generation operation and consumes no Credits.

Use the submitting application's identity and a key with task-query access. The [General application key steps](../README.md#get-an-api-key) and [detailed key guide](https://platform.acedata.cloud/documents/platform-credential-create?lang=en) explain access. Do not use the example's recorded task ID to look up another application's work.

## Retrieve one task

Replace `TASK_ID` with the ID from your own submission:

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/tasks \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"action":"retrieve","id":"TASK_ID"}'
```

Recorded completed-task excerpt from the audio guide's v6 example; song metadata, the second candidate and account-specific billing fields are omitted:

```json
{
  "id": "c409f30d-4b2f-4ad9-8ae7-f394e367713d",
  "type": "audios",
  "created_at": 1796115741.863,
  "started_at": 1796115741.863,
  "finished_at": 1796115800.404,
  "elapsed": 58.541,
  "request": {"action":"generate","model":"chirp-v6","prompt":"A song for Christmas"},
  "trace_id": "f9ff7920-2b74-4c69-867b-183cd41166fa",
  "response": {
    "success": true,
    "task_id": "c409f30d-4b2f-4ad9-8ae7-f394e367713d",
    "trace_id": "f9ff7920-2b74-4c69-867b-183cd41166fa",
    "data": [
      {
        "id": "15b56d7a-1ad1-4dc6-bc74-79b102caceeb",
        "title": "Room for One More Chair",
        "model": "chirp-v6",
        "state": "succeeded",
        "audio_url": "https://cdn.acedata2.cloud/suno/15b56d7a-1ad1-4dc6-bc74-79b102caceeb.mp3",
        "duration": 231.96
      }
    ]
  }
}
```

HTTP 200 means **lookup succeeded**, not that the underlying operation succeeded. When `finished_at` is missing or null, keep querying the same task after a few seconds. After it is set, inspect `response.success`, then the result state and fields. Failures are in `response.error`. The [Quickstart](../README.md#quickstart) shows submission, pending and completed envelopes for the same task.

`created_at`, `started_at` and `finished_at` use Unix seconds and can be fractional; `elapsed` is seconds. `request` is the submitted operation body, while `response` is its terminal response. Do not confuse `response.data[].id` (a song ID for subsequent processing) with the task ID.

## Batch query operation

Submit `{"action":"retrieve_batch","ids":["TASK_ID_1","TASK_ID_2"]}` to the same endpoint with the same headers. The response has `items`, `count`, and `total`; inspect each item independently for completion and success. Do not assume one completed item means the entire batch has finished.

## Result fields

| Operation | Completed task result |
| --- | --- |
| Song generation | `response.data[]`; play or download each successful track's `audio_url` |
| MP3 / WAV export | `response.data[0].file_url` |
| MP4 export | `response.data.video_url`, only on success |
| MIDI extraction | `response.data[].instruments` and their note events, not a file URL |

New song cover art may appear in `image_url` and `image_large_url`; cover art or a preview URL does not establish completion. Historical tasks keep their originally stored media links. Download important terminal media promptly.

## Project Task Results

The same `POST /suno/tasks` request with `action=retrieve` also polls the `task_id` returned by `POST /suno/projects`. A project task is complete only when the task record has `finished_at`; check `response.success` before using `response.data`, and inspect `response.error` on failure. An accepted task ID is not proof that generation, candidate submission, or rendering succeeded.

Read uploaded audio IDs from `response.data.candidate.audio_id`, generated candidates from `response.data.candidates[]` and their `response.data.operation_id`, and rendered audio from `response.data.audio_id` and `response.data.audio_url`. After `add_track` or `commit_candidate`, use the new `response.data.version_id` for later project operations. Project task results are objects, not song arrays.

If a submission times out, query the original task or replay the same project request with its original `Idempotency-Key`; do not submit a new paid generation while its result is uncertain. See the [project workflow and limitations](../README.md#studio-projects-beta).

## Errors

Distinguish query errors from terminal generation errors. For authentication or access failures, verify the key permissions and submitting application; on 429 reduce query frequency. Preserve the task ID and trace ID for support. A client timeout is not permission to start another paid generation. See the [public task reference](https://platform.acedata.cloud/documents/suno-tasks?lang=en) and [full guide](https://platform.acedata.cloud/documents/suno-tasks-integration?lang=en).
