# Moe Shawky

I’m a first-generation agentic engineer at [Morningstar Enterprises](https://morningstar.us.com/). I’m pursuing **frontier intelligence without a frontier budget**.

When an agent edits the wrong file, I want to know whether it found the right code, chose the right change, and wrote exactly what it intended. Those are three different places to lose an afternoon. They’re also a good way into my work.

### Find the code. Make the edit.

- [**ix**](https://github.com/moeshawky/ix) builds a compressed index of three-character sequences so a search can skip files that can’t contain a match. Use it from the command line or Python.
- [**moesniper**](https://github.com/moeshawky/moesniper) lets an agent replace a range of lines without fighting shell quoting. It takes hex-encoded input, writes atomically and supports undo.

### How small can the decision model be?

For [**RockAndEgg v2**](https://github.com/moeshawky/RockAndEgg-313M-v2), I kept the first 10 of Qwen3-0.6B-Base’s 28 transformer blocks. The resulting 313M-parameter model gave me a way to study what survives pruning on classification and semantic similarity tasks.

[**RockAndEgg v3**](https://github.com/moeshawky/rockandegg-v3-code) tackles a different problem. Given a state and a set of allowed actions, can a small model score the options directly? The repo covers training, evaluation and serving. [Get the v3 weights on Hugging Face](https://huggingface.co/moeshawky/RockAndEgg-313M-v3).

- [**orn_g4**](https://github.com/moeshawky/orn_g4) explores a second way to shrink models. Quantize weights to three levels, then measure how much accuracy a low-rank correction can recover.
- [**sia-hu**](https://github.com/moeshawky/sia-hu) pairs model diagnostics with inference traces. Sia examines internal signals such as weight spectra. Hu records the requests and responses.

### How I work

I call my engineering method **Seshat**. Define what has to work, measure the constraints, and find the cheapest experiment that could prove the design wrong.

For a model mirror, that experiment is a download into an empty cache. I once had two repositories showing the right filenames, sizes and hashes. Both downloads returned 404. The Git LFS pointers had made the trip. The weights hadn’t.

More tools I’ve built include [llmosafe](https://github.com/moeshawky/llmosafe) for runtime guardrails, [runtimo](https://github.com/moeshawky/runtimo) for process tracking, and [moesh](https://github.com/moeshawky/moesh) for remote shells that survive a disconnect.

[Hugging Face](https://huggingface.co/moeshawky) · [ModelScope](https://www.modelscope.ai/profile/moeshawky) · [AtomGit](https://gitcode.com/moeshawky) · [Writing](https://moethinks.libermoe.com/)
