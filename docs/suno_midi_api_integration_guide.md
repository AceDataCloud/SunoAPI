# Suno MIDI Generation API Integration Guide

Extract instrument and note events with `POST /suno/midi`. First generate or upload audio you are authorized to process, run `/suno/audios` with `action: "all_stems"`, and wait for that task to complete. Select **one completed stem's `data[].id`** as the MIDI request's `audio_id`. Do not use the original full song or the separation task ID.

Use the [General application key](../README.md#get-an-api-key). This request selects the drum stem from the recorded separation example; replace its ID with your own completed stem.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/midi \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"audio_id":"57e07045-43bb-40b3-9989-d57e0083339e"}'
```

Recorded terminal response excerpt, with the remaining notes omitted:

```json
{
  "success": true,
  "task_id": "8341d069-c6ec-4f93-b441-42aa1f038e76",
  "trace_id": "32c6f889-fe35-402d-b801-9854791a7e54",
  "data": [
    {
      "state": "complete",
      "instruments": [
        {
          "name": "drums",
          "program": 0,
          "is_drum": true,
          "notes": [
            {"pitch":37,"start":7.5625,"end":7.5640624999999995,"velocity":0.48031496062992124},
            {"pitch":37,"start":8.1875,"end":8.188541666666666,"velocity":0.4645669291338583}
          ]
        }
      ]
    }
  ]
}
```

The result is note data, **not a downloadable `.mid` file**. `pitch` is the note number, `start` and `end` are seconds, and `velocity` is normalized intensity. Preserve each instrument's `program` and `is_drum` when converting events to a MIDI file in your application.

For asynchronous use, add `async: true` and optionally a caller-owned HTTPS `callback_url`. Poll the returned task ID through `/suno/tasks`; wait for `finished_at`, inspect `response.success`, then read `response.data[].instruments`. Do not resubmit because an accepted task has not finished. See the [polling Quickstart](../README.md#quickstart) and [full MIDI guide](https://platform.acedata.cloud/documents/suno-midi-integration?lang=en).
