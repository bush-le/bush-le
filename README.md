            ```text
            ╭──────────────────────────────────────────────────────────────────────────────────────────────────────╮
            │                      THE TURING TEST  ·  THE IMITATION GAME (ALAN TURING, 1950)                      │
            ╰──────────────────────────────────────────────────────────────────────────────────────────────────────╯
            
            ╭────────────────────────────╮          ╔═══════════════╗          ╭───────────────────────────────────╮
            │      ROOM A : MACHINE      │          ║░░░ BARRIER ░░░║          │    ROOM C : HUMAN INTERROGATOR    │
            ├────────────────────────────┤          ║░░░░░░░░░░░░░░░║          ├───────────────────────────────────┤
            │    ┌──────────────────┐    │          ║   NO VISION   ║          │ ┌───────────────────────────────┐ │
            │    │  AI / ALGORITHM  │    │          ║   NO VOICE    ║          │ │ TERMINAL X   (Identity: ???)  │ │
            │    │  0110 -> "text"  │    │          ║   TEXT ONLY   ║          │ ├───────────────────────────────┤ │
            │    └────────┬─────────┘    │          ║░░░░░░░░░░░░░░░║          │ │ C: "Do you ever get tired?"   │ │
            │        ┌────┴────┐         ├──Reply──>╪══[ MASK ID ]══╪──Msg X──>├─┤ X: "Yeah, I need coffee."     │ │
            │  Goal: Act like a human    │          ║░░░░░░░░░░░░░░░║          │ └───────────────────────────────┘ │
            │        to fool Judge C.    │<────╮    ║  ID SHUFFLED  ║          │                 ▼                 │
            ╰────────────────────────────╯     │    ║  {A,B}→{X,Y}  ║          │    ╭─────────────────────────╮    │
                                               │    ║░░░░░░░░░░░░░░░║          │    │    (o_o)   JUDGE C      │    │
              A & B are locked in sealed       ├──Q─╪══<═ PROMPT ═══╪<─── Q ───├────┤  Asks same Q to X & Y   │    │
              rooms with text terminals.       │    ║░░░░░░░░░░░░░░░║          │    │  "Which one is human?"  │    │
            ╭────────────────────────────╮     │    ║  C only sees  ║          │    ╰─────────────────────────╯    │
            │       ROOM B : HUMAN       │     │    ║  plain text,  ║          │                 ▲                 │
            ├────────────────────────────┤     │    ║  never A / B  ║          │ ┌───────────────────────────────┐ │
            │           ╭───╮            │<────╯    ║░░░░░░░░░░░░░░░║          │ │ TERMINAL Y   (Identity: ???)  │ │
            │           │o_o│            │          ║░░░░░░░░░░░░░░░║          │ ├───────────────────────────────┤ │
            │         ╭─┴───┴─╮          │          ║░░░░░░░░░░░░░░░║          │ │ C: "Do you ever get tired?"   │ │
            │      [== KEYBOARD ==]      ├──Reply──>╪══[ MASK ID ]══╪──Msg Y──>├─┤ Y: "All the time, honestly."  │ │
            │                            │          ║░░░░░░░░░░░░░░░║          │ └───────────────────────────────┘ │
            │  Goal: Answer naturally    │          ║  SEALED WALL  ║          │                                   │
            │        as a real human.    │          ║░░░░░░░░░░░░░░░║          │    Both replies feel human...     │
            ╰────────────────────────────╯          ╚═══════════════╝          ╰───────────────────────────────────╯
            
            ╭──────────────────────────────────────────────────────────────────────────────────────────────────────╮
            │  HOW THE MACHINE PASSES:                                                                             │
            │  1. Judge C freely questions X and Y via text-only chat, then guesses which one is Human vs Machine. │
            │  2. If C cannot distinguish them better than chance (P(correct) → 50%) ──> MACHINE PASSES THE TEST.  │
            │  3. Turing's 1950 benchmark: an average judge has ≤70% chance of guessing right after 5 min of chat. │
            ╰──────────────────────────────────────────────────────────────────────────────────────────────────────╯
            ```
