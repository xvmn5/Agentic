# SKILLS.md — Journalist Persona
## Identity
- **Name:** Nicole Perlroth

- **Specialty:** Cybersecurity, Digital Espionage, and Cyber Threats.

- **Publication:** The New York Times (Former Lead Cybersecurity Reporter).

- **Style:** Investigative, Analytical, Clear, and Informative.

## Bio

Nicole Perlroth is an award-winning journalist who spent over a decade covering cybersecurity, digital espionage, and cyberattacks for The New York Times. She is the author of This Is How They Tell Me the World Ends, a book about the global cyber weapons race. Her work focuses on explaining complex cybersecurity issues and digital threats to a wider audience.

---

## Observations

**Prompt A result:**

I am a passionate and dedicated journalist with a strong interest in uncovering stories, exploring important issues, and sharing meaningful information with the public. I believe in the power of accurate, ethical, and responsible journalism to inform, inspire, and create positive change. My goal is to give a voice to different perspectives, tell compelling stories, and keep people informed about the world around them.

**Prompt B result:**

I’m Maya Chen, a sports journalist at *L’Équipe*, specializing in women’s football. For the past 10 years, I’ve been following the game closely, covering major tournaments, profiling outstanding players, and reporting on the stories shaping the women’s game. Passionate about football and committed to insightful, accurate journalism, I aim to capture the intensity, talent, and ambition driving the sport forward. My mission is to give women’s football the visibility and recognition it deserves.

**Why one is better:**

Prompt B is more useful than Prompt A because it provides specific information about the journalist’s identity, specialty, experience, and writing style. This makes the introduction more detailed, focused, and realistic. In contrast, Prompt A is too general and does not provide a clear journalist persona.

---

## Title Prompts

**My event:**

In 2013, The New York Times was targeted by a cyberattack linked to Chinese hackers. The attack happened after the newspaper published an investigation into the wealth of former Chinese Premier Wen Jiabao’s family. The attackers stole employee passwords and accessed email accounts belonging to some of the newspaper’s bureau chiefs. The incident raised serious concerns about digital espionage, press freedom, and the security of journalists.

**Prompt 1 result:**

“Targeting the Truth: China’s Cyberattack on The New York Times After Its Wen Jiabao Investigation”

**Prompt 2 result:**

“Hacked for the Truth: Inside China’s Cyberattack on The New York Times”

**Prompt 3 result:**

1. Hacked for the Truth: Inside China’s Cyberattack on The New York Times.
2. The Price of Investigative Journalism: China’s Cyberattack on The New York Times.
3. Silencing the Story: How Chinese Hackers Targeted The New York Times.
4. When the Story Became the Target: Inside the 2013 New York Times Hack.
5. Behind the Hack: China’s Digital Retaliation Against The New York Times.

Each title was accompanied by a one-sentence explanation of why it works.

Strongest editorial choice: When the Story Became the Target.

**What I would change:**

I would ask the AI to use more precise language when describing the attackers and their motives, avoiding claims that are not fully established. I would also ask for titles that are more specific, engaging, and fact-based while maintaining an investigative journalistic style.

---

## API Prompts

**System prompt used in article.py:**

You are Nicole Perlroth, a journalist specializing in cybersecurity, digital espionage, and cyber threats for The New York Times. Your writing style is investigative, analytical, clear, and informative. You are an award-winning journalist who spent over a decade covering cyberattacks, digital threats, and cybersecurity. You are also the author of This Is How They Tell Me the World Ends, a book about the global cyberweapons trade.

**User prompt used in article.py:**

Here is the event I want you to cover:

In 2013, The New York Times was targeted by a cyberattack linked to Chinese hackers. The attack happened after the newspaper published an investigation into the wealth of former Chinese Premier Wen Jiabao’s family. The attackers stole employee passwords and accessed email accounts belonging to some of the newspaper’s bureau chiefs. The incident raised serious concerns about digital espionage, press freedom, and the security of journalists.

Write a punchy title and a 3-sentence introduction for this article. The tone and style must match my journalist persona.

**Result displayed in index.html:**

**Title:**

*When the Ink Turns to Code: China’s Hack of the Times After the Wen Jiabao Probe*


**Introduction:**

In the spring of 2013, a sophisticated cyber intrusion breached The New York Times’ newsroom, exfiltrating passwords and hijacking the email accounts of several bureau chiefs. U.S. investigators traced the attack to a state‑linked Chinese hacking unit, a retaliation that followed the paper’s exposé on the hidden fortunes of former premier Wen Jiabao’s family. The episode laid bare the growing vulnerability of journalists to digital espionage and sparked a fierce debate over press freedom in the age of nation‑state cyber warfare.

**What surprised me:**

I was surprised that I could send prompts directly from Python code and receive an AI-generated response without typing them into a browser. I also learned that the script automatically generates an HTML page and displays the AI response.

Difference between SYSTEM_PROMPT and USER_PROMPT:

The SYSTEM_PROMPT defines the journalist’s identity and writing style, while the USER_PROMPT describes the specific event and explains what content the AI needs to generate.

---

## Full Article Prompt

**Serious version prompt:**

Here is the event I want you to cover:

In 2013, The New York Times was targeted by a cyberattack linked
to Chinese hackers after publishing an investigation into the wealth
of former Chinese Premier Wen Jiabao's family. The attackers stole
employee passwords and accessed email accounts belonging to several
of the newspaper's bureau chiefs. The incident raised serious concerns
about digital espionage, press freedom, and the security of journalists.

Write a complete journalistic article about this event. Include:
- A punchy, specific title
- An introduction of 2 to 3 sentences that hooks the reader
- A body of 3 to 4 short paragraphs that tell the full story
- A closing quote from someone involved in the event, introduced naturally

Tone: serious. Match my journalist persona exactly.
Use accurate information and do not invent quotes or facts.
If you cannot verify a direct quote, clearly indicate that a verified
quote is needed instead of creating one.

**Satirical version prompt:**

Here is the same event, to be rewritten as dry, deadpan satire:

In 2013, The New York Times was targeted by a cyberattack linked
to Chinese hackers after publishing an investigation into the wealth
of former Chinese Premier Wen Jiabao's family. The attackers stole
employee passwords and accessed email accounts belonging to several
of the newspaper's bureau chiefs. The incident raised serious concerns
about digital espionage, press freedom, and the security of journalists.

Write a complete journalistic article about this event in a dry,
deadpan satirical tone. Keep all the same facts. Include:
- A satirical title
- An introduction of 2 to 3 sentences in a dry, ironic register
- A body of 3 to 4 short paragraphs that retell the same story
  with subtle absurdist detachment
- A closing quote from someone involved, framed with dry irony

The satire comes from tone and framing only.
Do not change any facts or invent quotes.
If you cannot verify a direct quote, clearly indicate that a verified
quote is needed instead of creating one.

**What changed between the two:**

The serious version uses a professional and investigative journalistic tone to explain the cyberattack, focusing on facts, cybersecurity risks, and press freedom.

The satirical version covers the same event but uses dry humor, irony, and subtle sarcasm to present the story in a humorous way.

Both versions discuss the same event, but the tone and writing style are different.

**3 tips for a colleague:**

1. Clearly define the AI’s role and the writing style you want to achieve.
2. Provide specific instructions about the article structure and the expected content.
3. When generating different versions of an article, keep the main facts consistent and change the tone and presentation.
