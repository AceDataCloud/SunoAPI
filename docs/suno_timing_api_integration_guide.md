# Suno Timing API Integration Guide

Use `POST /suno/timing` to align a completed song's lyrics to its audio. Supply its song UUID as `audio_id`, not the generation task ID. Get a [General application key](../README.md#get-an-api-key), generate a song first, and replace the recorded Window Lights ID below with your own source.

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/suno/timing \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"audio_id":"3f8c1800-7a96-4a2b-811f-5fee716a9e32"}'
```

Recorded response excerpt. Arrays are shortened; the displayed values are actual results, not a complete transcript.

```json
{
  "success": true,
  "task_id": "192b701b-8050-40f4-960c-29b54fd4822a",
  "trace_id": "b177ad51-617a-452a-a4ff-1115e8d2b347",
  "data": {
    "aligned_words": [
      {"word":"[Verse]\nWindow ","success":true,"start_s":13.097,"end_s":13.727,"p_align":0.99},
      {"word":"lights ","success":true,"start_s":13.91583,"end_s":14.86,"p_align":0.99},
      {"word":"across ","success":true,"start_s":14.99667,"end_s":15.7,"p_align":0.99}
    ],
    "waveform_data": [0.14492, 0.20651, 0.1787],
    "hoot_cer": 0.15671641791044777,
    "is_streamed": false,
    "aligned_lyrics": [
      {
        "text": "Window lights across the bay",
        "start_s": 13.097,
        "end_s": 16.188,
        "section": "Verse",
        "words": [
          {"text":"Window","start_s":13.097,"end_s":13.727},
          {"text":" lights","start_s":13.727,"end_s":14.86},
          {"text":" across","start_s":14.86,"end_s":15.68},
          {"text":" the","start_s":15.7,"end_s":15.94},
          {"text":" bay","start_s":15.948,"end_s":16.188}
        ]
      }
    ]
  }
}
```

`aligned_words` provides raw word/phrase alignment: `word`, alignment `success`, `start_s`, `end_s`, and `p_align` confidence from 0 to 1. `aligned_lyrics` groups timed words into lyric lines and sections for scrolling lyrics. Its boundaries need not match every raw word boundary. All times are seconds from the source audio's start; `waveform_data` contains waveform samples.

Use these times **and listening** to select a complete phrase for replacement, not fixed array indexes. Recheck the chosen edited song's timing before editing again: lyric metadata is not proof of what was actually sung. See the [replacement procedure](suno_audios_generation_api_integration_guide.md#replace-section) and [full timing guide](https://platform.acedata.cloud/documents/suno-timing-integration?lang=en).
