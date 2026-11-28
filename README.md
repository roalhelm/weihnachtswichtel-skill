# Weihnachtswichtel-Skill: Wichtel-Ideen für jeden Tag · Christmas Elf Ideas

![Weihnachtswichtel mit Wichtelbrief vor seiner Wichteltür im Schnee](assets/weihnachtswichtel-skill-wichtel-ideen.png)

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Ein KI-Assistent, der euch hilft, einen Weihnachtswichtel zum Leben zu erwecken. Euer Kind wird im Advent jeden Morgen von etwas Neuem überrascht, und ihr braucht abends nur ein paar Minuten zum Aufbauen.

Ihr sucht **Wichtel-Ideen** für jeden Tag, schnelle **Wichtel-Streiche**, einen fertigen **Wichtelbrief** oder Ideen rund um die **Wichteltür**? Der Skill plant eure ganze Wichtelzeit vom Einzug bis Heiligabend, passend zum Alter eures Kindes und zu dem, was ihr zu Hause habt. Kostenlos, für Claude, ChatGPT, Gemini und Copilot.

![So funktioniert der Weihnachtswichtel-Skill: Interview, Geschichte, jeden Abend eine Wichtel-Idee, Steckbrief](assets/weihnachtswichtel-ideen-so-funktionierts.png)

### So funktioniert es

1. **Kurzes Interview:** Die KI fragt in zwei bis drei Runden nach eurem Kind (Name, Alter, kann es lesen, Lieblingsthemen), nach dem Wichtel (Name, neu oder schon bekannt, Charakter) und nach eurem Rahmen (Zeitraum, Zeit pro Abend, vorhandenes Material, Tabus, besondere Tage).
2. **Geschichte:** Daraus entsteht eine Geschichte über die ganze Adventszeit, mit Ankunft, Streichen, großem Einsatz und Abschied.
3. **Jeden Tag:** Ihr fragt z. B. „Was machen wir heute Nacht?“ und bekommt eine schnelle Variante (ca. 5 Min.) und eine große Variante (ca. 15 bis 20 Min.), die Materialliste und einen kindgerechten Wichtelbrief. Für Kinder, die noch nicht lesen, gibt es zusätzlich eine Bildbrief-Idee.
4. **Steckbrief:** Die KI führt einen kurzen Wichtel-Steckbrief mit allem, was schon passiert ist. Den könnt ihr in einen neuen Chat einfügen, falls die KI sich nicht erinnert.

Die Regeln im Skill sorgen für harmlose Streiche, Sicherheit (keine echten Flammen, keine Kleinteile für Kleinkinder) und einen Wichtel, der nie mit dem Weihnachtsmann droht.

### Dateien

| Datei | Wofür |
|---|---|
| [`dist/weihnachtswichtel.zip`](dist/weihnachtswichtel.zip) | Skill zum Hochladen in Claude (Deutsch) |
| [`skills/weihnachtswichtel/SKILL.md`](skills/weihnachtswichtel/SKILL.md) | Derselbe Skill als Datei (Claude Code) |
| [`prompts/weihnachtswichtel-prompt-de.md`](prompts/weihnachtswichtel-prompt-de.md) | Text zum Einfügen in ChatGPT, Gemini und andere KIs |

### Installation

#### Claude (claude.ai, Desktop-App)
1. [`dist/weihnachtswichtel.zip`](dist/weihnachtswichtel.zip) herunterladen (auf der Dateiseite oben rechts auf „Download“ klicken).
2. In Claude **Einstellungen → Fähigkeiten** öffnen. Falls nötig, **Codeausführung und Dateierstellung** einschalten, das brauchen Skills.
3. Unter **Skills** auf **Skill hochladen** klicken und die ZIP-Datei auswählen.
4. Einen neuen Chat starten und schreiben: **„Ich möchte einen Weihnachtswichtel für mein Kind planen.“**

Tipp: Legt in Claude ein eigenes **Projekt** für den Wichtel an und führt alle Tage im selben Projekt. Dann bleibt der Steckbrief griffbereit.

Ohne Skills (z. B. kostenloser Plan): Ein Projekt anlegen und den Inhalt von [`prompts/weihnachtswichtel-prompt-de.md`](prompts/weihnachtswichtel-prompt-de.md) in die **Projektanweisungen** einfügen.

#### Claude Code
Den Ordner `skills/weihnachtswichtel` nach `~/.claude/skills/` kopieren:
```bash
git clone https://github.com/roalhelm/weihnachtswichtel-skill.git
cp -r weihnachtswichtel-skill/skills/weihnachtswichtel ~/.claude/skills/
```

#### ChatGPT (eigener GPT)
Eigene GPTs erstellen braucht ein bezahltes ChatGPT-Abo. Nutzen können ihn danach auch andere.
1. In ChatGPT links auf **GPTs** und dann auf **Erstellen** klicken.
2. Zum Reiter **Konfigurieren** wechseln.
3. **Name:** z. B. „Weihnachtswichtel-Planer“. **Beschreibung:** „Plant jeden Tag eine Wichtel-Überraschung für dein Kind.“
4. Den kompletten Inhalt von [`prompts/weihnachtswichtel-prompt-de.md`](prompts/weihnachtswichtel-prompt-de.md) in das Feld **Anweisungen** kopieren (auf der Dateiseite gibt es oben rechts einen Kopieren-Knopf).
5. **Gesprächseinstiege**, z. B.:
   - Ich möchte einen Weihnachtswichtel für mein Kind planen.
   - Was macht unser Wichtel heute Nacht?
   - Plane die nächste Woche.
   - Zeig mir den Steckbrief.
6. Optional: **Bildgenerierung** eingeschaltet lassen, dann kann der GPT auch Bildbriefe zeichnen.
7. **Erstellen** klicken und den Link mit anderen teilen.

Ohne Abo: Den Text einfach als erste Nachricht in einen neuen Chat einfügen.

#### Google Gemini (Gem)
1. In Gemini links **Gems ansehen** (bzw. **Gem-Manager**) öffnen und **Neues Gem** wählen.
2. **Name:** z. B. „Weihnachtswichtel-Planer“.
3. Den Inhalt von [`prompts/weihnachtswichtel-prompt-de.md`](prompts/weihnachtswichtel-prompt-de.md) in **Anweisungen** einfügen.
4. **Speichern** und das Gem starten mit: „Ich möchte einen Weihnachtswichtel für mein Kind planen.“

#### Microsoft Copilot
**Mit Arbeits- oder Schulkonto (Microsoft 365 Copilot):** Dort kann man einen eigenen Agenten bauen und mit Kollegen teilen.
1. Copilot öffnen (z. B. in Teams oder unter m365.cloud.microsoft) und links auf **Agent erstellen** (bzw. **Agents → Neuer Agent**) klicken.
2. Zum Reiter **Konfigurieren** wechseln.
3. **Name:** z. B. „Weihnachtswichtel-Planer“. **Beschreibung:** „Plant jeden Tag eine Wichtel-Überraschung für dein Kind.“
4. Den kompletten Inhalt von [`prompts/weihnachtswichtel-prompt-de.md`](prompts/weihnachtswichtel-prompt-de.md) in **Anweisungen** einfügen (der Text ist unter der Grenze von 8.000 Zeichen).
5. Unter **Eingabeaufforderungen für den Einstieg** z. B. „Ich möchte einen Weihnachtswichtel für mein Kind planen.“ und „Was macht unser Wichtel heute Nacht?“ eintragen.
6. **Erstellen** klicken. Über **Teilen** könnt ihr den Agenten Kollegen freigeben, sofern eure IT das erlaubt.

**Mit privatem Konto (copilot.microsoft.com oder Copilot-App):** Hier gibt es keine eigenen Assistenten. Den Prompt-Text als erste Nachricht in einen neuen Chat einfügen und anhängen: „Bitte starte mit dem Interview.“ Für die nächsten Tage im selben Chat weitermachen oder den Steckbrief in einen neuen Chat einfügen.

#### Andere KIs (Mistral Le Chat, Perplexity, …)
Wo es eigene Assistenten, Agenten oder „Anweisungen“ gibt, dort den Prompt-Text einfügen. Sonst den Text als erste Nachricht in einen neuen Chat kopieren und am Ende anhängen: „Bitte starte mit dem Interview.“

### Tipps aus der Praxis
- Eine kleine **Wichteltür** an der Fußleiste und ein **Briefkasten** machen viel aus.
- Mehl oder Puderzucker, Malerkrepp, Papier, Stifte, Watte und ein Pappkarton reichen für viele Ideen.
- Erzählt der KI, was euer Kind gesagt oder gemalt hat. Der Wichtel greift das im nächsten Brief auf.
- Bitte gebt keine Adressen, Fotos oder andere sensible Daten eures Kindes ein. Vorname und Alter reichen.

---

## English

An AI assistant that helps you bring a Christmas elf to life. Your child wakes up to something new every morning of Advent, and you only need a few minutes each evening to set it up.

Looking for **Christmas elf ideas** for every night, quick **elf pranks**, a ready-made **elf letter** or ideas for your **elf door**? The skill plans your whole elf season from arrival to Christmas Eve, tailored to your child's age and to what you have at home. Free, for Claude, ChatGPT, Gemini and Copilot.

![How the Christmas Elf Skill works: interview, story, an elf idea every evening, profile](assets/christmas-elf-ideas-how-it-works.png)

### How it works

1. **Short interview:** The AI asks, in two or three rounds, about your child (name, age, can they read, favorite topics), the elf (name, new or returning, personality) and your setup (time frame, minutes per evening, materials you have, things that are off limits, special days).
2. **Story:** From that it builds a story across all of Advent, with arrival, pranks, a big mission and a farewell.
3. **Every day:** You ask e.g. "What do we do tonight?" and get a quick version (about 5 min) and a big version (about 15 to 20 min), the materials and a child-friendly elf letter. For children who can't read yet there's also a picture letter idea.
4. **Profile:** The AI keeps a short elf profile with everything that has happened so far. Paste it into a new chat if the AI doesn't remember.

The rules in the skill keep pranks harmless and safe (no real flames, no small parts for toddlers), and the elf never threatens anyone with Santa.

### Files

| File | Purpose |
|---|---|
| [`dist/christmas-elf.zip`](dist/christmas-elf.zip) | Skill to upload to Claude (English) |
| [`skills/christmas-elf/SKILL.md`](skills/christmas-elf/SKILL.md) | The same skill as a file (Claude Code) |
| [`prompts/christmas-elf-prompt-en.md`](prompts/christmas-elf-prompt-en.md) | Text to paste into ChatGPT, Gemini and other AIs |

### Installation

#### Claude (claude.ai, desktop app)
1. Download [`dist/christmas-elf.zip`](dist/christmas-elf.zip) (click "Download" at the top right of the file page).
2. In Claude, open **Settings → Capabilities**. If needed, turn on **Code execution and file creation**, which skills require.
3. Under **Skills**, click **Upload skill** and choose the ZIP file.
4. Start a new chat and write: **"I'd like to plan a Christmas elf for my child."**

Tip: Create a dedicated Claude **Project** for the elf and use it for every day. That keeps the profile at hand.

Without skills (e.g. free plan): create a project and paste the content of [`prompts/christmas-elf-prompt-en.md`](prompts/christmas-elf-prompt-en.md) into the **project instructions**.

#### Claude Code
Copy the `skills/christmas-elf` folder to `~/.claude/skills/`:
```bash
git clone https://github.com/roalhelm/weihnachtswichtel-skill.git
cp -r weihnachtswichtel-skill/skills/christmas-elf ~/.claude/skills/
```

#### ChatGPT (custom GPT)
Creating a custom GPT requires a paid ChatGPT plan. Others can use it afterwards.
1. In ChatGPT, click **GPTs** in the sidebar, then **Create**.
2. Switch to the **Configure** tab.
3. **Name:** e.g. "Christmas Elf Planner". **Description:** "Plans a daily elf surprise for your child."
4. Copy the full content of [`prompts/christmas-elf-prompt-en.md`](prompts/christmas-elf-prompt-en.md) into **Instructions** (the file page has a copy button at the top right).
5. **Conversation starters**, e.g.:
   - I'd like to plan a Christmas elf for my child.
   - What does our elf do tonight?
   - Plan the next week.
   - Show me the profile.
6. Optional: keep **image generation** on so the GPT can draw picture letters.
7. Click **Create** and share the link.

Without a paid plan: paste the text as the first message of a new chat.

#### Google Gemini (Gem)
1. In Gemini, open **Explore Gems** (or **Gem manager**) and choose **New Gem**.
2. **Name:** e.g. "Christmas Elf Planner".
3. Paste the content of [`prompts/christmas-elf-prompt-en.md`](prompts/christmas-elf-prompt-en.md) into **Instructions**.
4. **Save** and start the Gem with: "I'd like to plan a Christmas elf for my child."

#### Microsoft Copilot
**With a work or school account (Microsoft 365 Copilot):** you can build your own agent and share it with colleagues.
1. Open Copilot (e.g. in Teams or at m365.cloud.microsoft) and click **Create agent** (or **Agents → New agent**) in the sidebar.
2. Switch to the **Configure** tab.
3. **Name:** e.g. "Christmas Elf Planner". **Description:** "Plans a daily elf surprise for your child."
4. Paste the full content of [`prompts/christmas-elf-prompt-en.md`](prompts/christmas-elf-prompt-en.md) into **Instructions** (the text is below the 8,000-character limit).
5. Under **Starter prompts**, add e.g. "I'd like to plan a Christmas elf for my child." and "What does our elf do tonight?"
6. Click **Create**. Use **Share** to make the agent available to colleagues, if your IT allows it.

**With a personal account (copilot.microsoft.com or the Copilot app):** there are no custom assistants here. Paste the prompt text as the first message of a new chat and add: "Please start with the interview." Continue in the same chat on the following days, or paste the profile into a new chat.

#### Other AIs (Mistral Le Chat, Perplexity, …)
Wherever there are custom assistants, agents or "instructions", paste the prompt text there. Otherwise paste the text as the first message of a new chat and add: "Please start with the interview."

### Practical tips
- A small **elf door** on the baseboard and a **mailbox** go a long way.
- Flour or powdered sugar, masking tape, paper, pens, cotton balls and a cardboard box cover lots of ideas.
- Tell the AI what your child said or drew. The elf picks it up in the next letter.
- Please don't enter addresses, photos or other sensitive data about your child. First name and age are enough.

---

Menu names in the AI apps change from time to time. If a step looks different, look for "instructions", "custom assistant" or "skills". · Die Menünamen in den KI-Apps ändern sich ab und zu. Wenn ein Schritt anders aussieht, sucht nach „Anweisungen“, „eigener Assistent“ oder „Skills“.

License / Lizenz: [MIT](LICENSE)
