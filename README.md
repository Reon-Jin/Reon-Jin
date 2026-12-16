# Reon Jin

I build multi-agent systems and study how models learn, reason and adapt.

<img src="https://raw.githubusercontent.com/Reon-Jin/Reon-Jin/main/assets/research.svg" width="100%" alt="Selective updates to system components, recurrent computation in hidden states, and a changing embedding distribution">

### Questions I keep coming back to

<details>
<summary><b>01　Memory</b>　Can a model learn from experience directly in its weights?</summary>

Can a model use a past experience without putting it back in the prompt or retrieving it through RAG? Would separating short-term, task-specific and long-term memory help it recognize what matters now?

</details>

<details>
<summary><b>02　Self-improvement</b>　Can a system decide what to change about itself at each iteration?</summary>

In recursive self-improvement (RSI), can the system choose whether and how to update its weights, tool code, context assembly or training code? I’d let it change any combination of components, including none.

</details>

<details>
<summary><b>03　Heuristic search</b>　Can a search process remember what it has already ruled out?</summary>

In automated heuristic design (AHD), a child can differ from its parent yet repeat a discarded ancestor. Could a search-wide archive catch equivalent proposals before evaluation, even when the code looks different?

</details>

<details>
<summary><b>04　Token mixing</b>　What part of self-attention do we actually need?</summary>

My hypothesis is that the crucial operation is learning how to weight and combine information across tokens. How much of that ability survives if we change the query, key and value formulation, or replace self-attention entirely?

</details>

<details>
<summary><b>05　Latent reasoning</b>　Can a model think longer without writing more tokens?</summary>

Could recurrent Transformer layers refine a hidden state over several steps before decoding an answer? I’d compare accuracy, latency and total compute against explicit chains of thought.

</details>

<details>
<summary><b>06　Agent architecture</b>　How can agents follow a plan and still know when to revise it?</summary>

- **Planning** · How can an agent reliably execute a long plan, detect when its assumptions fail and revise it in time to improve completion rates?
- **Context** · What should the agent keep, compress or retrieve at each step to minimize token use without losing task quality?
- **Communication** · When should workers speak directly to one another, and when should they go through the coordinator? What should each message contain?
- **Evaluation** · At equal cost, when does a team produce better work than a single agent?

</details>

<details>
<summary><b>07　Token encoding</b>　Does every token need a fixed-length vector?</summary>

Could the size or structure of a token’s representation vary with its context? How would the next layer combine representations of different sizes?

</details>

<details>
<summary><b>08　Embedding geometry</b>　Can we pack token embeddings more tightly without losing meaning?</summary>

Could training reshape an unevenly occupied space so that fewer dimensions go unused? I’d test whether the new geometry preserves semantic neighborhoods and fine distinctions. Simply shrinking every distance would tell us little.

</details>

---

<details>
<summary><b>Background &amp; selected awards</b></summary>

Artificial Intelligence · Soochow University

- **National First Prize** · 7th Global Campus AI Algorithm Elite Competition · Team lead · [Fine-grained recognition](https://github.com/Reon-Jin/Fine-Grained-Recognition)
- **National Second Prize** · China Software Cup · Team lead

</details>

---

[**JYY-Code**](https://github.com/Reon-Jin/JYY-Code)　 /　 [Fine-grained recognition](https://github.com/Reon-Jin/Fine-Grained-Recognition)　 /　 [Market data](https://github.com/Reon-Jin/stock_prediction)　 /　 [UI archive](https://github.com/Reon-Jin/JYY-UI)
