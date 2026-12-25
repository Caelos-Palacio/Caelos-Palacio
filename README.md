# Carlos Palacio

Physics student in Bogotá. I build small tools that make AI coding agents prove their work: checks run as plain code, and when something cannot be known, the tool says so.

## Start here: rubber-duck

A Claude Code plugin that stops an agent from guessing at bugs. It has to explain the code step by step, check each step with a command, and find where its explanation is wrong before its edit tools unlock.

<a href="https://github.com/Caelos-Palacio/rubber-duck"><img src="https://raw.githubusercontent.com/Caelos-Palacio/rubber-duck/main/docs/media/demo.gif" width="640" alt="rubber-duck: claims are checked one by one, an edit is blocked until one is refuted, then the bug is fixed"></a>

```text
/plugin marketplace add Caelos-Palacio/rubber-duck
/plugin install rubber-duck@rubber-duck
```

Tried it? [Tell me where it got in your way](https://github.com/Caelos-Palacio/rubber-duck/issues/new).

## Also worth a look

- **[opus-studio](https://github.com/Caelos-Palacio/opus-studio)**: motion graphics written as code. Any frame can be rendered on its own, so a program can check the video.
- **[CADwitness](https://github.com/Caelos-Palacio/cadwitness)**: measures 3D-printable parts while an agent edits them: wall thickness, interference, strength margin. Alpha.
- **[agent-credential-broker](https://github.com/Caelos-Palacio/agent-credential-broker)**: lets an agent call an API without ever seeing the key. Experimental, not independently audited.

<details>
<summary>Smaller tools</summary>

- [rosetta-guards](https://github.com/Caelos-Palacio/rosetta-guards): catches paths, hashes and versions lost when a model summarizes.
- [realign](https://github.com/Caelos-Palacio/realign): finds project files that no longer agree with each other.
- [claude-agent-continuity](https://github.com/Caelos-Palacio/claude-agent-continuity): saves the work of a subagent that was cut off.
- [agent-observer](https://github.com/Caelos-Palacio/agent-observer): local usage logs for coding agents, without prompts or secrets.
- [pi-session-workspace](https://github.com/Caelos-Palacio/pi-session-workspace): sessions and checkpoints for the Pi terminal agent.
- [enlace](https://github.com/Caelos-Palacio/enlace): connects agents to applications through planned, exact operations. Experimental.
- [qwen-ncm-lab](https://github.com/Caelos-Palacio/qwen-ncm-lab): a preregistered model-distillation experiment, at an early stage.

</details>

I work with AI agents every day, including on these repositories.

*Estudio física en Bogotá y construyo herramientas para que los agentes de IA demuestren lo que hacen. Puedes escribirme en español.*
