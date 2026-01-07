## Rock Paper Scissors Plus — Agent-Based Game (Google ADK)
📌 Overview

This project implements Rock Paper Scissors Plus, an interactive command-line game powered by a Google ADK LLM agent.
The system cleanly separates deterministic game logic from agent-driven narration, ensuring robustness even when the LLM is unavailable.

The agent acts as a referee, responsible for explaining rules, narrating rounds, and commenting on scores, while the core game mechanics are handled programmatically.

### 🎯 Key Objectives (as per assignment)

Build an agent-based system using Google ADK

Define explicit tools / logic functions for game rules

Maintain persistent session state across turns

Ensure the system gracefully degrades if the LLM is unavailable

Avoid embedding game rules inside the LLM

✅ All objectives are met.

### 🧠 Architecture Overview
1. Game Logic Layer (Deterministic)

Implemented entirely in Python:

Player registration

Move validation (including one-time bomb rule)

Round resolution

Score tracking

Game termination after 3 rounds

This ensures:

Correctness

Repeatability

Independence from LLM availability

2. Agent Layer (Google ADK)

A Google ADK Agent is used as a narrator/referee, with responsibilities limited to:

Greeting the player

Explaining rules

Narrating valid rounds

Commenting on scores and progress

Maintaining conversational context via session memory

The agent never modifies state or rules.

### 🛠️ Tools & Rule Engine

Explicit rule functions are defined, including:

check_move(...) — validates player and bot moves

decide_winner(...) — determines round outcome

apply_result(...) — updates scores and bomb usage

These tools:

Are independent of the agent

Act as the source of truth

Prevent hallucinated or incorrect outcomes

The agent is instructed to rely on these rules for narration context.

### 🔁 Session Management

Uses InMemorySessionService

Maintains:

Player name

Conversation history

Round progression

Ensures continuity across turns

### ⚠️ LLM Reliability 

Gemini Flash models can occasionally return 503 (Service Unavailable) errors due to load.

### ▶️ How to Run
1. Prerequisites

- Python 3.10+

- Google ADK installed

2. Gemini API key set in .env
3. Run the ipynb file


GOOGLE_API_KEY=your_api_key_here

Run the game
