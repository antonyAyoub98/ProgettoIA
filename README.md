# Treasure Quest: AI-Driven Text Adventure

**Corso:** Intelligenza Artificiale  
**Studente:** Antony Ayoub (Matricola: 263745)

## Panoramica del Progetto
**Treasure Quest** è un'avventura testuale dark-fantasy generata proceduralmente sfruttando un'architettura ibrida basata su **Automated Planning (PDDL)** e **Large Language Models (LLM)**. L'obiettivo del progetto è dimostrare come un agente AI (Google Gemini tramite LangChain) possa interpretare una lore testuale per modellare formalmente la logica di gioco e generare un'interfaccia interattiva completa.

Il giocatore veste i panni di un avventuriero che deve esplorare un antico tempio labirintico, partendo dall'ingresso (`r1_entrance`) fino a raggiungere la stanza del tesoro (`r17_treasure_room`), sopravvivendo a trappole mortali e risolvendo enigmi.

## Architettura e Tecnologie
Il sistema è composto da tre moduli principali:

1. **Modellazione Logica (PDDL)**
   * Utilizzo del paradigma STRIPS con tipizzazione (`:typing`) e precondizioni negative (`:negative-preconditions`).
   * `domain.pddl`: Definisce le regole dell'ambiente (stanze, connessioni direzionali, porte chiuse a chiave, inventario, puzzle e il sistema a 3 vite).
   * `problem.pddl`: Inizializza lo stato del mondo (posizione degli oggetti, chiavi e stato delle trappole) e definisce il goal `(and (at r17_treasure_room) (not (dead)))`.

2. **Generazione e Validazione (Python + LangChain)**
   * `reflection_agents3.py`: Script Python che processa la lore di base (`lore_2_s.txt`) e interroga l'LLM per tradurla in codice PDDL strutturato, validandone il formato.
   * `reflection_agent3html.py`: Agente che prende in input la lore e i file PDDL generati per scrivere un file HTML/CSS/JS standalone giocabile, mappando visivamente la logica formale.

3. **Frontend Interattivo (HTML5)**
   * Interfaccia utente (`game.html` / `interactive_story.html`) senza dipendenze esterne. Permette la navigazione direzionale (N, S, E, O), l'interazione con l'inventario e la risoluzione degli enigmi per disattivare le trappole (es. pipistrelli, gas tossico).

## Meccaniche di Gioco
* **Sistema di Vite Booleano:** Il giocatore parte con 3 vite `(life1) (life2) (life3)`. Le trappole letali consumano le vite in modo sequenziale. Perdere l'ultima vita porta allo stato `(dead)` rendendo impossibile il completamento.
* **Esplorazione e Lock-and-Key:** Alcune stanze richiedono chiavi specifiche (k1, k2, k3, k4) sparse nel labirinto per essere esplorate.
* **Gestione Inventario & Puzzle:** Raccogliere oggetti (Torcia, Panno bagnato, Scudo, Asta di ferro) è essenziale per disinnescare le trappole basate su indovinelli.

## Requisiti e Installazione
1. Assicurarsi di avere **Python 3.8+** installato.
2. Installare le librerie necessarie:
   ```bash
   pip install langchain-google-genai
   ```
3. Esportare la propria API Key di Google Gemini:
   ```bash
   export GOOGLE_API_KEY="la_tua_api_key"
   ```
4. Eseguire gli script per rigenerare i file o l'HTML:
   ```bash
   python reflection_agents3.py
   python reflection_agent3html.py
   ```
5. Aprire il file `interactive_story.html` in un qualsiasi browser moderno per iniziare a giocare.
