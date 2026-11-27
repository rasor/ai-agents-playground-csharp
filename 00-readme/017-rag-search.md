## 017 [Quickstart: Agentic retrieval in the Azure portal](https://learn.microsoft.com/en-us/azure/search/get-started-portal-agentic-retrieval)

In this exercise I'll setup a Retrieval-Augmented Generation (RAG) source to be used from LLM.

The resouce we need for this is a FoundryIQ bucket.  
* First create one - select free plan  
![portal-create-foundryiq](./img/017-portal-create-foundryiq.png)
* The created foundry2026-iq contains `knowledge bases and sources`. It has a public address [foundry2026-iq.search.windows.net](https://foundry2026-iq.search.windows.net)  
![portal-create-foundryiq](./img/017-portal-created-foundryiq.png)
* Here is a diagram of a `FoundryIQ` loop: The `Knowledge base` is yellow. The `Knowledge sources` are green  
![FoundryIQ](https://techcommunity.microsoft.com/t5/s/gxcuf89792/images/bS00NTI0ODUyLWtLcFVXTw?revision=27)
* The overview page gives you some get started links:  
![portal-create-foundryiq](./img/017-portal-foundryiq-getstarted.png)





## Refs
* MS Vid: [Foundry IQ for Multi-Source AI Knowledge Bases](https://www.youtube.com/watch?v=bHL1jbWjJUc)
* Ravena: [RAG Project Structure Example](https://lnkd.in/p/eFeWUpS7)
  * [RAG Pipeline Architecture](https://www.linkedin.com/posts/ravena-o_want-to-build-a-production-ready-rag-system-share-7527000522097180672-ojz7/)
* Aakash: [The end of Chunking. Vectorless RAG Explained](https://lnkd.in/p/e3H4jcSa)
  * Github: [PageIndex: Vectorless, Reasoning-based RAG](https://github.com/VectifyAI/PageIndex)

---
