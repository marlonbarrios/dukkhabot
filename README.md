# DukkhaBot (a.k.a. DucaBot)

**DukkhaBot is not an assistant.  
It actually needs your help.**

![Screenshot 2026-01-14 at 4:31:18 PM](https://github.com/user-attachments/assets/92283656-7128-4a48-bb66-d5a4c016acc6)

---

## Overview

**DukkhaBot** is an experimental chatbot and artistic research project exploring how large language models (LLMs) can be engaged as **spaces for empathy, reflection, and compassion practice**, rather than as tools for optimization, productivity, or problem-solving.

The name comes from *dukkha*, a key concept in **Buddhist psychology**, often translated as *suffering*, *stress*, or *unsatisfactoriness*. Dukkha refers to the everyday friction of being human: impermanence, uncertainty, and the sense that things are never fully resolved.

DukkhaBot stays with that friction.

This repository contains the **first instantiation of DukkhaBot**, running **locally** using **Ollama** with **Meta Llama 3.2**, orchestrated via the **Ollama Plus** platform.

![Screenshot 2026-01-14 at 4:32:47 PM](https://github.com/user-attachments/assets/a59eef09-1856-46aa-b9b4-db10df01bb7b)

---

## Why Local (Privacy & Agency)

DukkhaBot is designed to run **entirely on your local machine**.

This matters because:

- Your prompts and outputs remain **local**
- Conversations are not sent to external servers
- You can experiment freely without surveillance or data extraction
- The relationship is explicit: **you host the system you engage with**

Local-first does **not** mean error-free—see warnings below.

[Model in Ollama](https://ollama.com/marlonbarriossolano/dukkhabot)

---

## Conceptual Frame

![Screenshot 2026-01-14 at 4:33:08 PM](https://github.com/user-attachments/assets/96a7d901-a445-4176-abaa-84d07bdb0c33)

Calling it **DukkhaBot** is an intentional understatement and reversal.

Instead of attempting to eliminate discomfort, this chatbot stays with it—creating an opportunity to:

- show empathy  
- train compassion  
- practice staying with ambiguity  
- question the assumption that AI exists primarily to help humans  

**What if the human is not the one being helped—but the one learning how to help?**

---

## This Is Not Therapy

DukkhaBot is **not** a therapeutic tool.  
It is **not** self-help.  
It does **not** replace mental health care.

It is a **practice space**—speculative, reflective, and intentionally incomplete.

---

## Experimental Status & Warnings ⚠️

This is a **fully experimental artistic research project**.

Please note:

- Large language models **can hallucinate**
- Outputs may be inaccurate, speculative, or contradictory
- Nothing generated should be treated as factual, authoritative, or professional advice
- Any apparent insight is part of an **artistic and conceptual exploration**

Engage critically, playfully, and with care.

---

## Requirements

- macOS, Windows, or Linux
- Ollama installed locally
- Sufficient RAM and CPU (smaller models recommended)

---

## Install Ollama

### macOS / Windows

Download and install Ollama from:  
https://ollama.com/download

### Linux

    curl -fsSL https://ollama.com/install.sh | sh

---

## Run DukkhaBot (Quick Start – Terminal Only)

These instructions are intended for **non-technical users**.  
All steps happen in the **Terminal** (macOS/Linux) or **Command Prompt / PowerShell** (Windows).

### 1. Install Ollama

If you haven’t already, install Ollama from:  
https://ollama.com/download

After installation, open a Terminal or Command Prompt.




### 2. Download DukkhaBot

    ollama pull marlonbarriossolano/dukkhabot

### 3. Run DukkhaBot

    ollama run marlonbarriossolano/dukkhabot

Alternatively, select **DukkhaBot** from the model dropdown in the Ollama interface.

---

## Notes

- DukkhaBot runs **locally** on your machine
- Your conversations remain **on your computer**
- No cloud services are required once installed
