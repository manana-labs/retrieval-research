# Which retriever, when?

> **Status:** research in progress. The code, data and scores aren't public yet. This page describes the question, the approach and where we are.

## The question

When an AI system answers from a collection of documents, it can only use what its retriever finds. If the retriever misses the key evidence, the answer will be incomplete or wrong, however good the model is.

There are many ways to retrieve: keyword search, embeddings, agents that explore files, knowledge graphs, small fine-tuned models, and combinations of these. They differ in cost and speed, and they fail in different ways. A method that works well on a small collection may not be the right one once it grows.

**As a corpus grows, which retrieval method still finds complete, reliable evidence within your cost and latency limits?**

Corpus size, cost and latency aren't the only things that decide which retrieval method to use. We also want to measure how the best choice depends on:

- **Data growth:** a method that suits a collection today may stop being the best choice if the collection doubles every few months.
- **Recall or precision:** some uses can't afford to miss a relevant document, while others can't afford to return irrelevant ones. The best method for one may not be the best for the other.
- **Wording:** people often search with different words, spellings or languages from those in the documents. Some methods cope with this much better than others.

![Four line charts of made-up data for four unnamed methods, with total corpus size in tokens on the horizontal axis. The vertical axes are recall, precision, cost per query and latency per query.](assets/question.png)

Size is measured in total tokens, not documents. When lengths are mixed, a few long documents can hold most of the text, so a document count says little about how much there is to search.

At any one size, the same measurements show what each method gives you for its cost:

![Two scatter plots of made-up data for the same four unnamed methods at one corpus size. Recall and precision are on the vertical axes and cost per query is on the horizontal axis. A dashed line marks the best score available at each cost.](assets/tradeoff.png)

A method below the dashed line costs at least as much as another that scores higher. A method can be worth its cost for precision but not for recall, which is why priorities matter.

*Both figures use dummy data, showing the kind of comparison we want to make. They aren't results, and Methods 1 to 4 don't stand for real methods.*

## Why it's still open

The closest work is [BM25 Wins at Scale](https://arxiv.org/abs/2607.26497) (Wang et al., 2026). It grows one corpus from 1.7M to 600M tokens, keeping every relevant document at each size. An agent searching raw files does well on the smallest corpora, and BM25 overtakes it at around 10M tokens. For questions that need evidence gathered from many places, the authors favour an agent that searches with BM25. We build on that design.

Other studies cover other parts of the question, and they don't all agree:

- **Dense retrieval and size.** [Reimers and Gurevych](https://arxiv.org/abs/2012.14210) found that dense retrieval loses quality faster than BM25 as the index grows, and one of their models ended up below it. [As We May Search](https://arxiv.org/abs/2606.29652) saw dense retrieval decline too, but stay ahead of BM25 up to 1M documents.
- **Agents with grep.** [Is Grep All You Need?](https://arxiv.org/abs/2605.15184) found that grep often beats vector search inside an agent, but the result depends on the agent and on how results are passed to it.
- **Graphs.** [Do We Still Need GraphRAG?](https://arxiv.org/abs/2604.09666) found that agentic search narrows GraphRAG's lead, while graphs keep an edge on complex multi-hop questions.
- **Choosing per query.** [RAGRouter-Bench](https://arxiv.org/abs/2602.00296) found that no single approach wins everywhere, and studies routing each query to one. We're asking an earlier question: what should you deploy in the first place?

We haven't found a study that varies corpus size and also does all of the following:

1. breaks results down by *why* a question is hard to retrieve for;
2. includes the cheap middle ground, such as one small-model call to rewrite the query before BM25;
3. reports precision alongside recall, cost and latency;
4. turns the results into a choice based on practical limits.

## What we're building

The main output is a **decision map**. You describe your situation, and it points to a retriever and a way to evaluate it.

| You describe | It suggests |
|---|---|
| Corpus size, growth and mix of document lengths | Which retriever to start with |
| How your questions differ from your documents | Which failures to test for |
| Cost and latency limits | What you give up by going cheaper |
| Whether a missed document or a wrong one hurts more | Which metric to optimise |

Behind it is an evaluation harness that runs every method on the same questions and scores them the same way. The map should only say what those runs support, including "we don't know yet".

## What a scenario looks like

*This example is invented. It shows the kind of reasoning we want the map to support, and isn't a result.*

A company wants to search its customer support history: millions of short tickets and a few hundred long manuals.

- **Questions:** customers write in several languages, misspell product names and use old names for renamed products.
- **Priority:** a missed safety report is worse than a few irrelevant results, so recall comes first.
- **Limits:** answers within a few seconds, at well under a cent per query.
- **Growth:** tickets grow every month, while manuals barely change.

The limits probably rule out an agent that explores files for every query. That leaves options such as BM25 with a query rewrite, or BM25 combined with dense retrieval. The evaluation should measure recall at a fixed cutoff, with separate scores for multilingual, misspelled and renamed-product questions, because an average could hide a failure in any of them.

The map should replace that "probably" with evidence.

## How we measure

**Methods.** We've run the first three and plan to add the rest:

- BM25 alone
- BM25 after one query rewrite by a small model (Claude Haiku)
- an agent (Claude Code) that searches with BM25
- *planned:* dense, hybrid, agentic grep, long context, GraphRAG and a small model fine-tuned with RL

**Traps.** Each question targets one way retrieval can fail. These examples are invented:

| Trap | Example |
|---|---|
| No shared words | Asks about "getting money back"; the document says "refund" |
| Cross-lingual | Asks in English; the answer is in Spanish |
| Spelling and transliteration | "Tchaikovsky" and "Chaykovsky" |
| Misspelled query | "warrenty clame" |
| Renamed entity | Uses a product's new name; most documents use the old one |
| Misleading phrase | "Cold start" the software problem, not the car problem |
| Constraint or negation | "Battery complaints, but not about charging" |
| Implied position | Asks whether someone supports an idea they never name directly |

Plain exact-match questions are included as a control.

**Ground truth.** Documents are judged against a written checklist: does this document answer this question, and which passage shows it?

**Metrics.** We track recall within the top N(20 now), precision, cost and latency. When a question has more than N relevant documents, finding N counts as full recall.

**Held fixed.** Methods are compared on the same questions, documents and ground truth. When we vary corpus size, every relevant document will stay in at every size.

## Progress so far

We started with a small pilot, to test the approach before scaling up.

**What we've built**

- **A test collection:** an internal, multilingual set of documents, from short posts to very long texts. We can't share it, so the public results will use a different dataset.
- **A question set:** most questions are written to expose one specific weakness, such as a misspelled name or an answer in another language. For every question, we keep a list of the documents that should be found.
- **A test setup:** it runs every method on the same questions and records what it found, what it cost and how long it took.

**What we've run**

Three methods, at one collection size: keyword search (BM25), keyword search with the query first rewritten by a small model, and an AI agent that runs its own searches.

**What we've learned so far**

- **The answer key has to be fair to every method.** Our lists of correct documents weren't complete. When we filled the gaps using one method's results, that method's score went up, partly because we had only checked what it found. So we'll check the results of every method before comparing them.
- **A small, cheap step may go a long way.** Keyword search struggles when the question and the document use different words. In early runs, having a small model rewrite the query first recovered many of the documents it had missed. We still need to confirm this with a complete answer key.

**What we can't say yet**

We can't say which method is best. The pilot covers one collection at one size with a small number of questions, and the answer key still needs checking by people. We'll publish scores once that's done.

## What's next

1. **Complete the answer key:** check the results of every method, and have people review those checks.
2. **Add the missing methods,** starting with dense and hybrid retrieval.
3. **Vary the corpus size** and replace the dummy data in the charts above with real results.
4. **Move to a public dataset** that can be shared, scales from small to large and supports the same traps.
5. **Publish** the findings first, then the benchmark and harness.

If the map shows a clear gap, a possible follow-up is a cheap, self-hosted retriever designed to fill it.
