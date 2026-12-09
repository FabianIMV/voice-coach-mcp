# Voice Coach (skill only)

This folder is the version of the plugin submitted to the Claude plugin directory. It ships only
the `voice-coach` coaching skill, which runs singing, English pronunciation and public-speaking
sessions and keeps a progress log.

The skill uses the voice-coach tools (microphone recording and local audio analysis), which come
with the full Voice Coach plugin. Without them, the skill says the tools are not connected and
does not make up results.

`skills/voice-coach` is a copy of the repository's `skills/voice-coach`; CI checks that both stay
identical.
