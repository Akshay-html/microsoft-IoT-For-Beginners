# IoT for Beginners — Project Overview

**Akshay Kumar · Batch A1 · Student S032**

This assignment covers five tasks in the Microsoft IoT for Beginners course. Each task has its own pull request with an explanation, a test result, or a small documentation change.

## What to say at the start of the viva

> My assignment had five parts. It covers how a virtual device gets audio, when the watering code sends an ON command, why a translator needs the source language, how to fix a speech example that breaks on special characters, and how to check that Python is set up correctly.

## The five tasks

### 1. Explain how the virtual device captures audio

The lesson tells learners that the Python speech libraries already handle audio capture. The microphone supplies the sound. Speech recognition uses that sound to produce text. The task was to read the guide and explain its purpose, who uses it, and how to view it. [Round 1 evidence](https://github.com/nst-org/microsoft-IoT-For-Beginners/pull/34/files)

### 2. Verify when the watering code sends an ON command

The server receives a soil-moisture reading and decides which command to send. Its Python code uses `soil_moisture > 450`. A local test ran the original function and recorded the commands it sent. [Round 2 evidence](https://github.com/nst-org/microsoft-IoT-For-Beginners/pull/35/files)

| Reading | Command sent |
| --- | --- |
| 449 | OFF |
| 450 | OFF |
| 451 | ON |

**What to remember.** Exactly 450 stays OFF because the reading has to be greater than 450.

### 3. Show why the translator needs language information

Imagine that a device receives the word `pie`. In English, it is a dessert. In Spanish, it means a foot. Our local example showed that the two messages look identical when they contain only the word. Adding `en` or `es` as the source-language tag lets the receiving device tell them apart. [Round 3 evidence](https://github.com/nst-org/microsoft-IoT-For-Beginners/pull/36/files)

### 4. Fix a broken text-to-speech example

The tutorial puts the words to speak inside a format called SSML. Text such as `Tea & toast < 5 minutes` caused an error because `&` and `<` have special meanings in that format. The fix used `escape(text)` in the lesson so the speech message is treated as ordinary text. The old example gave an error, and the fixed example could be read back as the original message. [Round 4 change and evidence](https://github.com/nst-org/microsoft-IoT-For-Beginners/pull/37/files)

### 5. Make the Python setup easier to check

The setup guide now tells learners how to see which Python their terminal is using before they install packages. The command prints the path to Python. A path inside `nightlight/.venv` means the project environment is active. The local demo showed the path switch when the environment was activated and switch back when it was deactivated. [Round 5 change and evidence](https://github.com/nst-org/microsoft-IoT-For-Beginners/pull/38/files)

```sh
python -c "import sys; print(sys.executable)"
```

## What to show in the demo

1. Open Round 1 and point to the paragraph that explains audio capture.
2. Show the three watering readings and explain why only 451 sends ON.
3. Show the two `pie` messages before and after adding the language tag.
4. Show the speech example failing before the fix and reading the same message after the fix.
5. Run the Python path command before and after activating the project environment. On macOS, use `python3` before activation if `python` is unavailable.

The checks ran locally. They covered the watering function’s outgoing command, the translator’s message data, the speech example’s markup, and the Python interpreter path. Live testing with a pump, a message broker, or Azure is outside the evidence presented here.
