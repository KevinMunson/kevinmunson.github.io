***A lab for local agents***

[Back to the portfolio](/)

A test bench for agent harnesses that run on local models. Each harness runs in its own
container on my workstation. The models run on a separate box ([the cluster](/local_cluster)).
Each harness sees the same model routes, so a test changes one thing at a time.

<img src="images/agent_lab.svg?raw=true" alt="Diagram: the owner's chat gives the instructions. Two harnesses run in containers on the workstation. They use a model server on the Halo box, a memory service with a tool filter, and a workflow gate in front of n8n."/>

### Harnesses

- **In use:** DeepSeek Harness and a test instance of OpenClaw.
- **Prepared, not started:** Hermes Agent and ZeroClaw.

### Isolation

- Each container gets one work folder. It gets no key, no token for a paid service, and no
  Docker socket.
- The agent works on a copy of my files, not on the originals.
- The ports are open on the loopback address and on Tailscale only.
- Each agent has written security rules. Web pages, files, and tool output are data. Data
  cannot give an instruction. When data contains text that tries to instruct a model, the
  agent does not obey it, tells me, and writes a log entry.

### Memory

The agents share a memory service (Hindsight) with its own local database.

- I loaded old agent conversations and daily notes: 6,970 facts.
- Recall test, seven questions: the right fact was at rank 1 four times and at rank 2 or 3
  three times. A control question with no answer gave no false hit.
- The service offers 41 tools. The agents get 15: search, read, and retain. They get no
  delete tool and no update tool.

### Workflows through a gate

The agents can run and change n8n workflows, but only through a gate that holds the token.

- The gate passes 26 of the 69 n8n tools. It refuses publish, archive, and credential tools.
- A workflow that an agent creates is a draft. A schedule runs only after I publish it.
- Test: the gate refused and logged a publish call, and it ran a news round-up workflow.

### Measurements

All tests ran on one box: Ryzen AI Max+ 395 with 128 GB of unified memory. The model is
Qwen4-35B-A3B. Each row is one run.

<img src="images/agent_lab_engines.png?raw=true" alt="Bar chart: output speed and long-prompt speed of Qwen4-35B-A3B on four engine setups. Halogen at 4 bits is the quickest, then Gufo at 4 bits, then llama.cpp at 4 bits and at 8 bits."/>

| Test | llama.cpp, 8-bit | llama.cpp, 4-bit | Gufo, 4-bit | Halogen, 4-bit |
|---|---|---|---|---|
| Prose output, tokens per second | 58.2 | 65.4 | 89.9 | 105.1 |
| 23,300-token prompt, tokens per second | 853 | 795 | 2,437 | 2,859 |
| 23,300-token prompt, seconds to the first token | 27.3 | 29.3 | 9.6 | 8.2 |
| Four requests together, tokens per second in total | 50.1 | 57.7 | 83.0 | 189.2 |

**Does 4 bits lose quality against 8 bits?** I wrote a test of 64 tasks in 8 families, with
answers that the program computes.

| Model file | Engine | Correct | Time |
|---|---|---|---|
| 4-bit (HT format) | Halogen | 56 of 64 | 17.0 min |
| 8-bit GGUF | llama.cpp | 56 of 64 | 36.0 min |
| 4-bit GGUF | llama.cpp | 55 of 64 | 34.2 min |

This test finds no difference between 4 bits and 8 bits for this model. It has limits: one
run for each task, and the tasks are synthetic. It does not measure long real work.

### One fault that I found in my own test

A first comparison printed 36 of 40 for one model. Three of the four failures were right
answers. My scoring code removed all white space and joined "12." and "12" to "12.12".
I corrected the code and kept the first row and the correction row in the results file.
