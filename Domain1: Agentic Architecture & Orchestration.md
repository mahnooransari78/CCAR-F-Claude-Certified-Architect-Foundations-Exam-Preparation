## CCAR-F-Claude-Certified-Architect-Foundations-Exam-Preparation

### Section 6: Domain 1 – Task Statement 1.1: Design and Implement Agentic Loops

**Simple Explanation**

This is the heart of how an AI agent actually works behind the scenes. An "agentic loop" (a repeating cycle where the AI takes actions, checks results, and decides what to do next) is the engine that lets Claude do more than just answer a question — it lets Claude use tools, check the outcome, and keep going until the job is done.

Here's how the loop works: you send a request to Claude. Claude responds, and that response includes a field called `stop_reason` — this tells you *why* Claude stopped talking. If `stop_reason` is `"tool_use"`, it means Claude wants to use a tool (like looking up a customer's order) before it can continue. Your code should then actually run that tool, take the result, and **add it back into the conversation history** so Claude can see it and reason about what to do next. This repeats — possibly many times — until `stop_reason` becomes `"end_turn"`, which means Claude is done and has given its final answer.

An important concept here is that Claude — not your code — decides which tool to call and when, based on reasoning about the situation. This is different from a rigid **decision tree** (a fixed flowchart: "if X, always do Y") or a **pre-scripted sequence** of tool calls. The power of agentic loops is that Claude can adapt to unexpected situations, rather than blindly following a script.

The guide also warns about common mistakes (**anti-patterns** — bad habits that seem reasonable but cause problems) when building this loop:
- Don't try to guess when Claude is "done" by reading its natural language text (like looking for the words "I'm finished") — this is unreliable. Use `stop_reason` instead, since it's a structured, dependable signal.
- Don't rely mainly on an arbitrary cap on the number of loop iterations (like "stop after 10 rounds no matter what") as your main way of ending the loop — that's a safety net, not the real stopping mechanism.
- Don't check "does the assistant have text content in its response" as your signal for completion — Claude can produce text *and* still want to call a tool.

**Important Points**

* `stop_reason: "tool_use"` → Claude wants to call a tool → your code runs it → add result to conversation → send again
* `stop_reason: "end_turn"` → Claude is finished → loop stops
* Tool results must be appended to conversation history so Claude can reason using the new info
* Claude (not hardcoded logic) decides which tool to call next — this is "model-driven" decision-making
* Anti-patterns to avoid: parsing text for "done" signals, relying on iteration caps as the primary stop mechanism, checking for text content as a completion signal

**Difficult Words**

* stop_reason → a field in Claude's API response explaining why it stopped generating (e.g., wants a tool, or is finished)
* Anti-pattern → a common approach that looks reasonable but tends to cause problems
* Decision tree → a fixed, rule-based flowchart of "if this, then that" steps (as opposed to flexible AI reasoning)

**Quick Revision**

The agentic loop is the core cycle: send request → Claude responds → check `stop_reason` → if `"tool_use"`, execute the tool and feed the result back in → repeat until `"end_turn"`. Claude itself decides what tool to use next based on context, not a hardcoded script. Avoid unreliable stopping signals like text-parsing or arbitrary iteration limits — always rely on `stop_reason`. This is a heavily tested exam topic (Question 1's answer type from the sample questions relates closely to this idea of reliable, structured control).

---

### Section 6: Domain 1 – Task Statement 1.2: Orchestrate multi-agent systems with coordinator-subagent patterns

**Simple Explanation**

Ab hum baat karte hain multi-agent systems ki — yani jab ek se zyada AI agents mil kar kaam karte hain. Iska sabse common tareeqa hai **hub-and-spoke architecture** (yani ek center wala nizaam, jaisay pehiye ka center aur us se nikalti hui spokes/taarein). Is mein ek **coordinator agent** hota hai jo beech mein baitha hota hai, aur baaqi sab **subagents** (madadgar agents) us coordinator ke through hi baat karte hain — subagents aapas mein seedha baat nahi karte.

Yeh bohot zaroori baat hai: subagents apne aap coordinator ki poori conversation history nahi le paate. Matlab agar coordinator ne kisi cheez ke baare mein pehle baat ki hai, to subagent ko wo cheez automatically nahi pata hoti — coordinator ko wo information **explicitly (saaf saaf)** subagent ko prompt mein dena parta hai.

Coordinator ka kaam hota hai:
- Task ko chhote hisso mein todna (task decomposition)
- Sahi subagent ko sahi kaam dena (delegation)
- Har subagent se jo result aaye, unko jama karna (aggregation)
- Yeh decide karna ke kaunse subagents ki zaroorat hai — query ki mushkil (complexity) ke hisaab se, na ke hamesha sab ko bula lena

Ek bara masla jo yahan hota hai: agar coordinator task ko **bohot tang (narrow)** tareeqe se todta hai — yani sirf chand chhote hisso mein — to poora topic cover nahi hota. Jaise agar topic hai "creative industries par AI ka asar" aur coordinator sirf "digital art," "graphic design," aur "photography" pe subtasks banaye, to music, writing, aur film production chhoot jayenge — jabke wo bhi creative industries ka hissa hain.

Is masle ko theek karne ke liye kuch skills chahiye:
- Coordinator ko dynamically decide karna chahiye ke kaunse subagents chahiye — hamesha poori pipeline se guzarna zaroori nahi
- Research ka scope alag-alag subagents mein taqseem (divide) karna taake overlap na ho — matlab har agent ko alag subtopic ya source type do
- **Iterative refinement loop** banana — yani coordinator synthesis (final combined result) ko dekhe, agar kahin kami (gap) nazar aaye to dobara search/analysis subagents ko bhejta hai naye targeted sawalat ke sath, aur synthesis dobara chalata hai jab tak coverage mukammal na ho jaye
- Saari subagent communication coordinator ke through hi guzarni chahiye — is se observability (dekhne ki soojh), consistent error handling, aur controlled information flow milta hai

**Important Points**

* Hub-and-spoke: coordinator center mein, subagents uske through baat karte hain
* Subagents apne aap coordinator ki history inherit (wirsay mein) nahi lete
* Coordinator ka kaam: decomposition, delegation, aggregation, dynamic subagent selection
* Bara risk: bohot tang decomposition se poora topic cover nahi hota (jaise sample Question 7 mein dekha)
* Iterative refinement: gaps dekh kar dobara delegate karna, jab tak coverage complete ho

**Difficult Words**

* Coordinator agent → wo agent jo doosre agents ko manage karta hai
* Subagent → madadgar/chhota agent jo specific kaam karta hai
* Task decomposition → bare kaam ko chhote hisso mein todna
* Aggregation → alag-alag jagah se aaye results ko jama/mila kar ek banana
* Iterative refinement → baar baar behtar banane ka amal, jab tak result acha na ho jaye

**Quick Revision**

Multi-agent systems mein coordinator center hota hai jo sab subagents ko manage karta hai — subagents seedha aapas mein baat nahi karte aur automatically context nahi lete. Coordinator ka asal kaam hai: task todna, sahi agent chunna, results jama karna, aur zaroorat ke hisaab se dynamically decide karna. Sabse bara khatar (risk) yeh hai ke agar decomposition bohot tang ho to poora topic cover nahi hota — is ka hal hai iterative refinement, jahan coordinator gaps dekh kar dobara kaam karwata hai jab tak sab kuch cover na ho jaye.

---

### Section 6: Domain 1 – Task Statement 1.3:  Configure subagent invocation, context passing, and spawning

**Simple Explanation**

Yeh section batata hai ke technically subagents ko kaise "bulaya" (invoke/spawn) jata hai aur unhein zaroori information kaise di jati hai.

Sabse pehle, subagents ko bulane ka mechanism hai **Task tool**. Agar coordinator ko subagents bulane hain, to us ke `allowedTools` (yani jo tools use karne ki ijazat hai) mein "Task" zaroor shamil hona chahiye — warna coordinator subagent spawn hi nahi kar sakega.

Ab yaad rahe jo pichle section mein kaha tha — subagent apne aap coordinator ka context nahi le pata. To iska matlab yeh hai ke coordinator ko subagent ke **prompt mein hi seedha** poori zaroori information dalni parti hai. Jaise agar synthesis (final result banane wala) subagent ko chahiye web search ke results aur document analysis ke findings, to yeh sab cheezein coordinator ko us ke prompt mein complete tareeqe se likhni parengi — sirf reference dena kaafi nahi.

Ek aur important cheez hai **AgentDefinition** — yeh wo configuration hai jisme har subagent type ke liye likha jata hai: uska description (kaam kya hai), system prompt (usay kya instructions milengi), aur tool restrictions (usay kaunse tools use karne ki ijazat hai).

Phir hai **fork-based session management** — yani agar aap ek hi analysis se shuru karke alag-alag directions explore karna chahte hain (jaise do alag approaches try karna), to aap ek shared baseline se "fork" (shaakh nikaal) kar sakte hain — matlab ek jagah se shuru karke do alag rastay try karna, dono independent rehte hain.

Kuch practical skills jo yahan zaroori hain:
- Pichle agents ke poore findings ko seedha subagent ke prompt mein daalna (na ke sirf ishara dena)
- **Structured data formats** use karna taake content (asal maloomat) aur metadata (jaise source URL, document ka naam, page number) alag rahein — is se attribution (kis source se kya aaya) theek se preserve hoti hai
- **Parallel subagents** spawn karna — matlab ek hi coordinator response mein kai Task tool calls ek sath bhej dena, alag-alag turns mein nahi. Is se speed (latency) behtar hoti hai
- Coordinator ke prompts is tarah design karna ke wo research ke **goals aur quality criteria** batayein, na ke step-by-step exact procedure — is se subagent ko adapt karne ki flexibility milti hai

**Important Points**

* Task tool = subagents spawn karne ka mechanism; `allowedTools` mein "Task" hona zaroori hai
* Subagent context automatically inherit nahi hota — explicitly prompt mein dena parta hai
* AgentDefinition = description + system prompt + tool restrictions har subagent type ke liye
* Fork-based session management = shared baseline se alag-alag approaches explore karna
* Parallel Task calls = ek hi response mein multiple subagents bulana (latency kam karta hai)
* Coordinator ko goals/criteria dena chahiye, step-by-step procedure nahi (flexibility ke liye)

**Difficult Words**

* Invocation → kisi cheez ko bulana/chalu karna (yahan: subagent ko activate karna)
* Spawning → naya subagent/process banana aur shuru karna
* AgentDefinition → configuration jo batati hai subagent kya hai aur kya kar sakta hai
* Fork (fork_session) → ek jagah se do ya zyada alag raste banana, dono independent
* Attribution → yeh batana ke koi maloomat kis source se aayi

**Quick Revision**

Subagents ko Task tool ke zariye bulaya jata hai, aur coordinator ke allowedTools mein "Task" hona zaroori hai. Subagents automatically context nahi lete, to unko zaroori maloomat explicitly prompt mein deni parti hai — structured format mein, taake content aur metadata (source info) alag rahein. Parallel Task calls se speed behtar hoti hai, aur coordinator ke prompts mein goals/criteria dena procedure se zyada acha hai kyun ke isse subagent flexible reh sakta hai. Fork-based sessions se alag approaches ek hi baseline se explore ki ja sakti hain.

---

### Section 6: Domain 1 – Task Statement 1.4:  Implement multi-step workflows with enforcement and handoff
patterns

**Simple Explanation**

Yeh section batata hai ke kaam ka sahi order (sequence) kaise yaqeeni banaya jaye, aur jab human ko involve karna paray to us handoff (transfer) ko sahi tareeqe se kaise kiya jaye.

Sabse pehli important baat: **programmatic enforcement** aur **prompt-based guidance** mein farq samjhna. Programmatic enforcement ka matlab hai — code mein hi sakht (hard) rules likh dena, jaise hooks ya prerequisite gates (yani "pehle yeh step complete ho, phir hi agla step chal sakta hai"). Prompt-based guidance ka matlab hai — sirf Claude ko prompt mein bata dena ke "yeh order follow karo," lekin yeh guarantee nahi hoti ke Claude hamesha usay follow karega.

Jab kaam **deterministic compliance** (yani 100% guarantee, koi galti ki gunjaish nahi) maangta hai — jaise identity verify karna zaroori hai refund process karne se pehle — to sirf prompt instructions kaafi nahi hote. Wajah yeh hai ke prompt instructions ka **failure rate non-zero hota hai** (matlab kabhi kabhi Claude phir bhi galti kar sakta hai, chahe usay prompt mein bata diya ho). Financial ya security-sensitive kaamon mein yeh risk qabool nahi ki ja sakti — is liye programmatic enforcement zaroori hoti hai.

Phir hai **structured handoff protocols** — jab case ko beech mein human ko dena paray (mid-process escalation), to us insaan ko poori detail deni chahiye: customer ki maloomat, root cause analysis (asal masla kya tha), aur recommended actions (kya karna chahiye). Aisa is liye kyunke wo insaan poori conversation transcript nahi dekh sakta — to usay ek complete, organized summary chahiye taake wo foran samajh kar aage barh sake.

Kuch practical skills yahan zaroori hain:
- **Programmatic prerequisites** implement karna — jaise `process_refund` tab tak block rahe jab tak `get_customer` ne verified customer ID return na kiya ho
- Agar customer ka message mein kai alag masle (multi-concern) hon, to unhein alag items mein todna, har ek ko shared context ke sath investigate karna, phir sab ko mila kar ek unified (mukammal) jawab dena
- Jab escalate karna paray, to structured summary banana: customer ID, root cause, refund amount, aur recommended action — taake human agent ko poori situation samajhne mein waqt zaya na ho

**Important Points**

* Programmatic enforcement (hooks, gates) = guaranteed/deterministic compliance
* Prompt-based guidance = probabilistic, kabhi fail ho sakta hai — sensitive kaamon (jaise financial) ke liye kaafi nahi
* Deterministic compliance zaroori hai jahan galti ki gunjaish na ho (jaise refund se pehle identity verify)
* Handoff summary mein hona chahiye: customer details, root cause analysis, recommended actions
* Multi-concern requests ko alag-alag todna, phir unified response dena

**Difficult Words**

* Enforcement → sakhti se lagoo karna (yaqeeni banana ke koi rule tootey na)
* Deterministic → hamesha same, guaranteed result — koi random/galti ka chance nahi
* Probabilistic → jisme kabhi sahi, kabhi galat ho sakta hai — 100% guarantee nahi
* Prerequisite gate → aisi shart jo pehle poori honi chahiye tabhi agla kaam ho sakta hai
* Handoff → kaam ya case ko kisi aur (jaise insaan) ke hawale karna

**Quick Revision**

Jab kaam mein 100% guarantee chahiye (jaise refund se pehle identity verify), to sirf prompt instructions par bharosa nahi karna chahiye — programmatic enforcement (hooks/gates) zaroori hai, kyunke prompts kabhi fail ho sakte hain. Jab customer ke multiple masle hon, unhein alag-alag investigate karke ek unified jawab banana chahiye. Jab escalation zaroori ho, to human ko ek structured summary (customer ID, root cause, recommended action) dena chahiye taake wo bina poori history parhe foran madad kar sake.

---

### Section 6: Domain 1 – Task Statement 1.5: Apply Agent SDK hooks for tool call interception and data
normalization

**Simple Explanation**

Yeh section **hooks** ke baare mein hai — hooks ek tarah ka "beech mein rok kar check karne wala" mechanism hai jo agentic loop ke darmiyan chalta hai, taake aap tool calls ya tool results ko control/modify kar sakein, bina Claude ke reasoning process mein khud dakhal diye.

Do tarah ke hook patterns important hain:

1. **PostToolUse hook** — yeh tool ka result **wapas aane ke baad** usay pakar leta hai, aur Claude ko dikhane se pehle usay transform (tabdeel) kar deta hai. Misaal: agar aapke alag-alag MCP tools alag formats mein data dete hain — koi Unix timestamp (number ki shakal mein waqt), koi ISO 8601 (standard date format), koi numeric status codes (jaise "1" ka matlab "complete") — to PostToolUse hook in sab ko ek **normalize** (yaksaan/consistent) format mein badal deta hai, taake Claude ko confusion na ho.

2. **Tool call interception hook** — yeh tool call **jaane se pehle** usay pakarta hai, taake business rules lagoo kiye ja sakein. Misaal: agar refund $500 se zyada ka hai, to yeh hook us tool call ko rok kar (block) usay human escalation ki taraf mor deta hai (redirect).

Ab yahan wahi core idea dobara aata hai jo pichle section mein tha: **hooks deterministic guarantee dete hain, jabke prompt instructions probabilistic hote hain**. Matlab agar business rule zaroori hai ke kabhi na tootay (jaise "$500 se zyada refund kabhi bhi bina insaan ke na ho"), to is ke liye hook use karna chahiye, na ke sirf Claude ko prompt mein bata dena "please $500 se zyada refund mat karna" — kyunke Claude kabhi is instruction ko miss bhi kar sakta hai.

Practical skills:
- PostToolUse hooks banana jo alag-alag MCP tools ke heterogeneous (mukhtalif) data formats ko normalize karein, Claude ko dene se pehle
- Tool call interception hooks banana jo policy-violating (rule tornay wali) actions ko block karein — jaise $500 se zyada refund — aur usay alternative workflow (jaise human escalation) ki taraf bhej dein
- Yeh samajhna ke kab hooks zaroori hain (jab guaranteed compliance chahiye) aur kab sirf prompt instructions kaafi hain (jab thora bohot flexibility chal sakti hai)

**Important Points**

* PostToolUse hook = tool result aane ke baad usay transform/normalize karta hai
* Tool call interception hook = tool call jaane se pehle usay rok kar rule check karta hai
* Hooks = deterministic (guaranteed) compliance
* Prompt instructions = probabilistic (kabhi fail ho sakte hain)
* Misaal: refund $500 se zyada ho to hook usay block kare aur escalation ki taraf bhej de

**Difficult Words**

* Hook → ek chhota program jo kisi specific moment par (jaise tool call se pehle ya baad) automatically chal jata hai
* Normalize → mukhtalif formats ko ek jaisi, consistent shakal mein badalna
* Heterogeneous → mukhtalif/alag-alag qisam ka (yahan: alag data formats)
* Intercept → beech mein rok lena, aage jaane se pehle

**Quick Revision**

Hooks Claude ke agentic loop mein beech mein "check karne" ka mauka dete hain. PostToolUse hook tool ke result ko normalize karta hai (mukhtalif formats ko yaksaan banata hai), jabke tool call interception hook policy-violating actions (jaise bara refund) ko block kar ke escalation ki taraf bhej deta hai. Jab business rule mein koi galti ki gunjaish na ho, hooks use karna chahiye — kyunke yeh guaranteed hain, jabke sirf prompt instructions par bharosa karna risky hai.

---

### Section 6: Domain 1 – Task Statement 1.6:  Design task decomposition strategies for complex workflows

**Simple Explanation**

Yeh section batata hai ke ek bara kaam ko chhote hisso mein todne (decompose karne) ke do mukhtalif tareeqe hain, aur kis situation mein kaunsa tareeqa istemal karna chahiye.

Pehla tareeqa hai **prompt chaining** — yani ek fixed (mustaqil), sequential (silsilewaar) pipeline. Isme aap pehle se hi decide kar lete hain ke steps kya honge, aur wo hamesha usi tarteeb (order) mein chalte hain. Misaal: code review mein pehle har file ko alag-alag analyze karo, phir sab files ke darmiyan connections (cross-file integration) check karne ka ek alag pass chalao. Yeh tareeqa un kaamon ke liye acha hai jo **predictable** (pehle se maloom) hote hain — jaise multi-aspect reviews jahan aapko pata hai kya steps chahiye.

Dusra tareeqa hai **dynamic adaptive decomposition** — is mein steps pehle se fix nahi hote, balke jo cheez pichle step mein pata chalti hai, us ke hisaab se agla step decide hota hai. Yeh tareeqa **open-ended** (khule/anishchit) kaamon ke liye behtar hai — jaise "ek purani (legacy) codebase mein comprehensive tests add karo." Is mein pehle codebase ka structure samjho, phir high-impact (zyada zaroori) areas identify karo, phir ek plan banao jo aage chal kar naye discoveries (dependencies) ke hisaab se khud ko adapt kare.

Dono approaches ki apni jagah hai — sawal yeh nahi ke kaunsa "behtar" hai, balke yeh hai ke **kaam ki nature** kya hai. Agar kaam predictable hai aur steps pehle se maloom hain → prompt chaining. Agar kaam open-ended hai aur aage kya milega yeh pata nahi → dynamic decomposition.

Practical skills:
- Sahi decomposition pattern chunna: predictable, multi-aspect reviews ke liye prompt chaining; open-ended investigation ke liye dynamic decomposition
- Bare code reviews ko todna: pehle per-file (har file alag) local analysis, phir ek separate cross-file integration pass — is se **attention dilution** (dhyaan bat jaana, jab bohot sari files ek sath dekhi jayein) se bacha ja sakta hai
- Open-ended kaam (jaise legacy codebase mein tests add karna) ko todne ka tareeqa: pehle structure map karo, phir high-impact areas dhoondo, phir ek prioritized plan banao jo dependencies discover hone par khud ko adjust kare

**Important Points**

* Prompt chaining = fixed, sequential steps — predictable kaamon ke liye
* Dynamic adaptive decomposition = steps jo aage chal kar findings ke hisaab se badalte hain — open-ended kaamon ke liye
* Bare code review ko per-file + cross-file integration pass mein todna attention dilution rokta hai
* Open-ended task decomposition: structure map → high-impact areas → adaptive prioritized plan

**Difficult Words**

* Decomposition → bare kaam ko chhote, manageable hisso mein todna
* Prompt chaining → pehle se fix kiye gaye steps ka silsila jo Claude ek ke baad ek follow karta hai
* Adaptive → jo halaat/naye maloomat ke hisaab se khud ko badal le
* Attention dilution → jab bohot zyada cheezein ek sath dekhi jayein to har cheez par dhyaan kam ho jata hai

**Quick Revision**

Do decomposition strategies hain: **prompt chaining** (fixed sequence, predictable kaamon ke liye — jaise per-file phir cross-file code review) aur **dynamic adaptive decomposition** (steps jo aage discoveries ke hisaab se badalte hain — open-ended kaamon ke liye, jaise legacy codebase mein tests add karna). Sahi choice kaam ki nature par depend karti hai — predictable ho to chaining, unpredictable/open-ended ho to adaptive approach.

---

### Section 6: Domain 1 – Task Statement 1.7: Session State, Resumption, aur Forking Manage Karna

**Simple Explanation**

Yeh Domain 1 ka aakhri task statement hai, aur yeh baat karta hai ke lambi (long-running) sessions ko kaise sambhala jaye — jab kaam ek din mein khatam na ho aur aapko baad mein wapas aana pare.

Pehla concept hai **named session resumption**. Aap `--resume <session-name>` command use kar ke kisi purani, specific conversation ko dobara shuru kar sakte hain — jaise aap ne "refund-investigation" naam ki session banayi thi, to baad mein usi naam se wapas us conversation mein ja sakte hain, jahan se chhoda tha.

Dusra concept hai **fork_session** — yeh tab kaam aata hai jab aap ek hi shared baseline (jaise ek codebase ka analysis jo already ho chuka hai) se **do ya zyada alag directions** explore karna chahte hain. Misaal: agar aap ne code ka ek analysis kar liya hai, aur ab do alag testing strategies ya refactoring approaches compare karna chahte hain, to aap dono ko is analysis se "fork" kar sakte hain — matlab dono independent shaakhein (branches) banti hain, lekin dono ka starting point same hota hai.

Ek zaroori baat: jab aap purani session ko resume karte hain, aur us dauran files mein tabdeeliyan (changes) ho chuki hain, to aapko agent ko **explicitly** batana chahiye ke kaunsi files badli hain. Warna agent purani, stale (baasi) maloomat par kaam karta rahega jo ab sach nahi hai.

Ek aur important judgment call hai: **kab resume karna behtar hai aur kab bilkul nayi session shuru karke ek structured summary dena behtar hai**. Agar purana context abhi bhi zyada tar valid (sahi) hai, to resume karna theek hai. Lekin agar purane tool results **stale** ho chuke hain (jaise data change ho gaya ho), to nayi session shuru karna aur usmein ek saaf, structured summary daalna zyada reliable hota hai — kyunke stale tool results par resume karna galat faisle de sakta hai.

Practical skills:
- `--resume` ke sath session names use karna, taake specific investigation sessions ko waqt ke sath continue kiya ja sake
- `fork_session` use karna parallel exploration branches banane ke liye (jaise do testing strategies compare karna, ek hi codebase analysis se)
- Yeh faisla karna: resume karein (jab purana context zyada tar valid ho) ya nayi session shuru karein with injected summary (jab purane tool results stale ho chuke hon)
- Resumed session ko specific file changes ke baare mein batana — taake sirf us hissay ka targeted re-analysis ho, poori dobara exploration na karni pare

**Important Points**

* `--resume <session-name>` = specific named session ko dobara shuru karna
* `fork_session` = shared baseline se alag-alag independent branches banana
* Resume karte waqt file changes explicitly batana zaroori hai
* Resume vs. fresh session with summary: depend karta hai ke purana context/tool results valid hain ya stale ho chuke

**Difficult Words**

* Resumption → kisi ruki hui cheez ko dobara wahin se shuru karna jahan chhoda tha
* Fork → ek jagah se do ya zyada alag raste/branches banana
* Stale → purana ho chukna, ab valid/sahi na rehna
* Baseline → shuruaati/bunyadi point jahan se aage kaam banta hai

**Quick Revision**

`--resume` se aap named sessions ko dobara continue kar sakte hain, aur `fork_session` se aap ek shared analysis se alag-alag exploration branches bana sakte hain. Resume karte waqt file changes ka zikar zaroor karein, warna agent purani maloomat par kaam karega. Agar purane tool results stale ho chuke hain, to resume karne ke bajaye nayi session with structured summary zyada reliable hoti hai.

---
