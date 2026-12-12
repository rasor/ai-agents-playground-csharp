## 017 [Quickstart: Agentic retrieval in the Azure portal](https://learn.microsoft.com/en-us/azure/search/get-started-portal-agentic-retrieval)

In this exercise I'll setup a Retrieval-Augmented Generation (RAG) source to be used from LLM.  
It continues from prior pages using created Foundry project:`soren-9590` in resource group:`foundry2026-westus3`.  

### 1. FoundryIQ

The resouce we need for this is a **FoundryIQ** service - also called **Azure Search service**.  

#### 1a. Create FoundryIQ in Azure

* Go to [Foundry IQ](https://portal.azure.com/#view/Microsoft_Azure_ProjectOxford/CognitiveServicesHub/~/CognitiveSearch) in Azure Portal
* Create - select free plan  
![portal-create-foundryiq](./img/017-portal-create-foundryiq.png)
* The created foundry2026-iq contains `knowledge bases and sources`. It has a public address [foundry2026-iq.search.windows.net](https://foundry2026-iq.search.windows.net)  
![portal-create-foundryiq](./img/017-portal-created-foundryiq.png)
* Here is a diagram of a `FoundryIQ` loop: The `Knowledge base` is yellow. The `Knowledge sources` are green  
[![FoundryIQ](https://techcommunity.microsoft.com/t5/s/gxcuf89792/images/bS00NTI0ODUyLWtLcFVXTw?revision=27)](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-improve-recall-by-up-to-54-with-knowledge-bases/4524852#community-4524852-toc-hId--434416045)  
* The overview page gives you some get started links:  
![portal-create-foundryiq](./img/017-portal-foundryiq-getstarted.png)

Info: FoundryIQ is also called `Azure Search service`
```bash
# list FoundryIQs in my resource-group
az search service list -g foundry2026-westus3
```

#### 1b. Configure access

* Create a managed identity for FoundryIQ (IAM Scope)  
![system-assigned-mgndid](./img/017-portal-foundryiq-system-assigned-mgndid.png)

Assign the following roles to your (the data managers) user account (IAM Name):  
* **Search Service Contributor** (IAM Role),  
* **Search Index Data Contributor** (IAM Role), and  

Assign the following roles to other data readers accounts and to the Foundry project (IAM Name):  
* **Search Index Data Reader** (IAM Role).  

### 2. Azure Blob Storage account.

The Blob storage is one of many knowledge sources as you can see in the diagram above.  
So in this demo that is the source.

#### 2a. Create Blob Storage in Azure

* Go to [Storage accounts](https://portal.azure.com/#view/Microsoft_Azure_StorageHub/StorageHub.MenuView/~/StorageAccountsBrowse) in Azure Portal
* Create - select Fine tune a mode - to get Standard, LRS presets - or set them yourself  
![sportal-create-blob](./img/017-portal-create-blob.png)

```bash
# list Storage accounts in my resource-group
az storage account list -g foundry2026-westus3
```

#### 2b. Configure access

On your Azure Blob Storage account (IAM Scope), assign 
* **Storage Blob Data Contributor** (IAM Role) to the managed identity of your Foundry IQ service (IAM Name).  
![blob-access-to-foundryiq](./img/017-portal-blob-access-to-foundryiq.png)

On your Microsoft Foundry resource (IAM Scope), assign 
* **Cognitive Services User** (IAM Role) to the managed identity of your Foundry IQ service (IAM Name).  
![foundry-access-to-foundryiq](./img/017-portal-foundry-access-to-foundryiq.png)

On the blob storage (IAM Scope), assign
* **Storage Blob Data Reader** (IAM Role) to yourself (IAM Name) or to a group that needs access.  
![foundry-access-to-foundryiq](./img/017-portal-create-blob-container2.png)

#### 2c. Upload sample data

Create a container `earth-at-night-data` in your blob storage  
![create-blob-container](./img/017-portal-create-blob-container.png)

Upload sample data [nasa-earth-at-night.json](https://github.com/Azure-Samples/azure-search-sample-data/tree/main/nasa-e-book/earth-at-night-json) into container `earth-at-night-data`  
![blob-container-uploaded](./img/017-portal-blob-container-uploaded.png)  

### 3. Deploy models

### 3a. Deploy **Indexer** model

To be able to create an index of the knowledge source data we need a model for **text-to-vector conversion**.  
You can use any `text-embedding` model, such as `text-embedding-3-small`.  
![model-text-embedding](./img/017-foundry-catalog-model-text-embedding.png)  

Deploy the model to Foundry  
![model-text-embedding-deploy](./img/017-foundry-catalog-model-text-embedding-deploy.png)  

Model is now deployed  
![model-text-embedding-deployed](./img/017-foundry-catalog-model-text-embedding-deployed.png)  

### 3b. Deploy **Chat completion** model

We need a `Chat completion` model for the FoundryIQ Knowlegde base.  
It runs queries towards knowledge sources and merge results and answer.  

We want to use the playground (= **Instant**) model `gpt-5-mini`. That model we can immediately use without deploying it - meaning we are not charged using it in this testing phase.  
But we need its url address and its apikey. We can find it in Foundry Catalog by filtering on `Instant` and `Chat Completion`:  
![chatcompletion-instant](./img/017-foundry-catalog-model-chatcompletion-instant.png)  

Select Gpt-5-mini  
![gpt5mini1](./img/017-foundry-catalog-model-gpt5mini1.png)  

Press Key button to get `Endpoint` and `key` and copy both.  
![gpt5mini-key](./img/017-foundry-model-playground-gpt5mini-key.png)  
You will need those two, when creating FoundryIQ Knowlegde base.  

### 4a. Create knowledge source

Knowledge source is a collection in your FoundryIQ in Azure.  
Select Azure blob  
![create-foundryiq-knowledgesource-blob-indexed](./img/017-portal-create-foundryiq-knowledgesource-blob-indexed.png)

Select the vectorizer  
![create-foundryiq-knowledgesource-blob-indexed](./img/017-portal-create-foundryiq-knowledgesource-blob-indexed2.png)

Create Azure blob source `earth-at-night-ks`  
![create-foundryiq-knowledgesource-blob-indexed](./img/017-portal-create-foundryiq-knowledgesource-blob-indexed2.png)

Azure blob source created `earth-at-night-ks`  
![created-foundryiq-knowledgesource-blob-indexed](./img/017-portal-created-foundryiq-knowledgesource-blob-indexed.png)

### 4b. Testing the knowledge source index

* Click on `earth-at-night-ks`  - then click on `earth-at-night-ks-index`
* Search for `Phoenix nighttime street grid visibility from space`
Nothing found!
![create-foundryiq-knowledgebase2](./img/017-portal-testing-foundryiq-knowledgesource-blob-indexed1.png)  
* With Elevated rights we can verify that we do have data.  
![create-foundryiq-knowledgebase2](./img/017-portal-testing-foundryiq-knowledgesource-blob-indexed2.png)  
* The fix was to give me - the user **Storage Blob Data Reader** [access to the blob](#2b-configure-access).  


### 5. Create knowledge base

A Knowledge base is an encaptiolation of an information domain e.g. Technical support knowlegde base.  
In FoundryIQ in Azure you have a collection of them.  
But we have an issue.
If we select `Add knowlegde base` we in next step add `knowledge source`, but we cannot add an **Instant** `Chat completion` model.  
We can only add a **Deployed** `Chat completion` model via that UI.  
![create-foundryiq-knowledgebase1](./img/017-portal-create-foundryiq-knowledgebase1.png)  

A workaround is to use the `Add knowlegde base (JSON)` option. So now you will need the endpoint and key from [3b.](#3b-deploy-chat-completion-model) for the **Instant** `Chat Completion` model.  
You will see  
![create-foundryiq-knowledgebase2](./img/017-portal-create-foundryiq-knowledgebase2.png)   

Replace it with  
```json
{
  "name": "earth-at-night-kb",
  "description": "",
  "knowledgeSources": [
    {
      "name": "earth-at-night-ks"
    }
  ],
  "models": [
    {
      "kind": "azureOpenAI",
      "azureOpenAIParameters": {
        "resourceUri": "<YOUR AZURE OPENAI RESOURCE URI>",
        "apiKey": "<YOUR AZURE OPENAI API KEY>",
        "deploymentId": "gpt-5-mini",
        "modelName": "gpt-5-mini"
      }
    }
  ],
  "retrievalInstructions": "Provide a two sentence concise and informative answer based on the retrieved documents.",
  "retrievalReasoningEffort": {
    "kind": "low"
  },
  "outputMode": "answerSynthesis"
}
```
To get access to gpt-5-mini model you need to truncate **endpoint**, so remove everything after `.services.ai.azure.com`.  
Then replace **resourceUri** and **apiKey** with **truncated endpoint** and **key** from 3b and `Save` it.  
Voila - you got your **knowledge base** using a free **instant** model.   

Read the [docs for Knowledge Base](https://learn.microsoft.com/en-us/rest/api/searchservice/knowledge-bases/create-or-update?view=rest-searchservice-2026-10-01&tabs=HTTP#request-body) if you need (more) details.  

In Foundry it seems like we still have some permission issues, though.
![earth-at-night-kb](./img/017-foundry-knowledgebase-earth-at-night-kb.png)

Lets try to test it. Prompt: 
```prompt
Why do suburban belts display larger December brightening than urban cores even though absolute light levels are higher downtown? Why is the Phoenix nighttime street grid is so sharply visible from space, whereas large stretches of the interstate between midwestern cities remain comparatively dim?
```

![test-foundryiq-knowledgebase1](./img/017-portal-test-foundryiq-knowledgebase1.png) 

It didn't respond with answers from the knowledge source.  

Then deleted the earth-at-night-kb and instead tried to create earth-at-night-kb2 via Foundry - with outputMode:extractiveData
![create-knowledgebase](./img/017-foundry-create-knowledgebase.png).  

But same issue with that one. 
It didn't respond with answers from the knowledge source. Neityher with Minimal nor low effort.  

Then changed to outputMode:answerSynthesis - still no results.


## Refs
* Foundry
  * [Microsoft Foundry capability reference](https://learn.microsoft.com/en-us/azure/foundry/concepts/capability-reference)
  * [Deploy Microsoft Foundry Models in the Foundry portal](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models)
* Foundry IQ
  * ! MS Vid: [Foundry IQ for Multi-Source AI Knowledge Bases](https://www.youtube.com/watch?v=bHL1jbWjJUc)
  * [What is managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
  * [Configure a Foundry IQ (Azure AI Search) service to connect using a managed identity](https://learn.microsoft.com/en-us/azure/search/search-how-to-managed-identities?tabs=cli-sys%2Cportal-user#create-a-system-managed-identity)
  * [Troubleshooting - Connect a Foundry IQ (Azure AI Search) knowledge base to Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/foundry-iq-connect?tabs=search%2Cpython#troubleshooting)
  * [Test role assignments](https://learn.microsoft.com/en-us/azure/search/search-security-rbac?tabs=cli%2Ctest-portal#test-role-assignments)
  * [Quickstart: Use Search explorer to run queries in the Azure portal](https://learn.microsoft.com/en-us/azure/search/search-explorer)
* Azure Blob Storage
  * VSCode extension: [Azure Storage](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestorage)
  * [Azure Blob Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/)
  * [Create an Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-cli)
* RAG
  * [Retrieval augmented generation (RAG) and indexes](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation)
  * Ravena: [RAG Project Structure Example](https://lnkd.in/p/eFeWUpS7)
    * [RAG Pipeline Architecture](https://www.linkedin.com/posts/ravena-o_want-to-build-a-production-ready-rag-system-share-7527000522097180672-ojz7/)
  * Aakash: [The end of Chunking. Vectorless RAG Explained](https://lnkd.in/p/e3H4jcSa)
    * Github: [PageIndex: Vectorless, Reasoning-based RAG](https://github.com/VectifyAI/PageIndex)
  * Vid: [RAG and Fine-Tuning Explained](https://www.linkedin.com/learning/rag-and-fine-tuning-explained/rag-fine-tuning-and-the-enterprise)
    * More vids from [Morten Rand-Hendriksen](https://www.linkedin.com/learning/instructors/morten-rand-hendriksen)
  * Vid: [Azure for Developers: Retrieval-Augmented Generation (RAG) with Azure AI](https://www.linkedin.com/learning/azure-for-developers-retrieval-augmented-generation-rag-with-azure-ai/intro-video-to-be-renamed)
    * Code: [azure-for-developers-retrieval-augmented-generation-rag-with-azure-ai](https://github.com/LinkedInLearning/azure-for-developers-retrieval-augmented-generation-rag-with-azure-ai)
    * Code: [hands-on-ai-building-rag-solutions-with-azure-ai-foundry-5277000](https://github.com/LinkedInLearning/hands-on-ai-building-rag-solutions-with-azure-ai-foundry-5277000)
    * More from [Ziggy Zulueta](https://www.linkedin.com/learning/instructors/ziggy-zulueta)
* LLM
  * [Intelligence vs Price](https://cloudprice.net/models/providers/azure_aifoundry?sortField=coding_index&sortOrder=false)
  * [LLM Leaderboard](https://llm-stats.com/leaderboards/llm-leaderboard?sort=index_code%3Adesc)  
 
---
