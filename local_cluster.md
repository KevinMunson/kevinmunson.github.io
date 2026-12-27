***A local LLM cluster at home***

[Back to the portfolio](/)

Three machines at home that run local language models. The first use is a personal agent.
The second use is my model experiments. This project is in the design stage.

<img src="images/local_cluster.svg?raw=true" alt="Diagram: the phone and the desktop connect through Tailscale to a router, and the router sends each request to one of three machines."/>

### Machines

| Machine | Hardware | Job |
|---|---|---|
| Workstation 1 | Threadripper, Radeon RX 7900 XTX 24 GB, Arch Linux | Training, LoRA work |
| Workstation 2 | Threadripper, Radeon RX 7900 XTX 24 GB, Windows 11 | Fast server for small models |
| Halo box | Ryzen AI Max+ 395, 128 GB unified memory, Ubuntu Server | Medium model, embedding, helper models |

### Design

- **Access:** Tailscale connects the phone and the desktop to the model servers. The servers
  accept no other connection.
- **One model on each box, with a router in front.** I split one model across two boxes
  (llama.cpp RPC) only when a model needs more memory than one box has.
- **Setup as code:** an Ansible playbook installs the system, the kernel, and llama.cpp with
  Vulkan on each box.

### Open questions

- Model server software: Lemonade Server or the plain llama.cpp server.
