# Reon Jin

I build tools for coding agents. I’m interested in what a system has to remember when the conversation ends.

### [JYY-Code](https://github.com/Reon-Jin/JYY-Code)　·　TypeScript / Bun

Two agents finish their patches. A reviewer rejects one. The session dies before either patch is merged.

**What should happen on restart?**

The approved patch should still be waiting to merge. The other agent should get the reviewer’s feedback. Neither should have to reconstruct the plan from a transcript.

That’s the design behind JYY-Code. Each agent works in an isolated workspace. A shared blackboard records updates, and each reader tracks its own position. The runtime keeps review and merge separate, so “done” has a precise meaning.

[Read the design](https://github.com/Reon-Jin/JYY-Code#readme)　·　[中文文档](https://github.com/Reon-Jin/JYY-Code/blob/main/README-zh.md)

### Other work

- [Fine-grained recognition](https://github.com/Reon-Jin/Fine-Grained-Recognition)　How much can a classifier learn from web images when their labels are unreliable? I use channel attention and three classification heads to study that question.
- [Market data pipeline](https://github.com/Reon-Jin/stock_prediction)　I turn prices, company filings and news into training samples, then trace predictions back to the data behind them.
- [JYY-UI](https://github.com/Reon-Jin/JYY-UI)　A personal archive of interface designs.

---

**一个还在想的问题**　如果上下文只够保留一条记录，应该留下当时的结论，还是那条足以推翻它的证据？
