---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# BUILDING A CONTEXTUAL CHATBOT WITH AMAZON BEDROCK KNOWLEDGE BASES

**Author:** [Văn Phú Hiền](https://www.facebook.com/profile.php?id=100038574930966)

A chatbot that can only answer basic questions has limited value. To be truly useful, a chatbot needs to answer based on a company's internal data. This post summarizes and shares a solution for building a chatbot with Amazon Bedrock Knowledge Bases.

### 1. RAG AND THE CHALLENGES OF BUILDING IT YOURSELF

Retrieval Augmented Generation (RAG) combines an LLM with a step that retrieves information from a private data store, keeping answers grounded in real data and reducing "hallucination". RAG consists of two flows:

- **Data ingestion:** Documents are split into chunks, converted into embeddings, and stored in a vector database.
- **Answer generation:** The question is converted into an embedding, the most similar chunks are found and added to the prompt so that the LLM can answer.

Building RAG yourself requires managing many components (vector database, retrieval, prompt, model) and choosing the chunk size, generating embeddings, and so on. This preparation can take several weeks.

### 2. AMAZON BEDROCK KNOWLEDGE BASES

This is a fully managed, serverless service:

- The StartIngestionJob API automatically splits chunks, creates embeddings, and writes them to the vector index.
- The RetrieveAndGenerate API retrieves the relevant chunks and calls the LLM to answer.
- All retrieved information comes with source citations.
- Supports short-term conversation memory through sessionId.

### 3. SOLUTION ARCHITECTURE

**Data ingestion flow:**

1. Upload documents to Amazon S3.
2. S3 triggers AWS Lambda to synchronize with the knowledge base.
3. Lambda calls StartIngestionJob. Documents are split into chunks, converted into embeddings with Amazon Titan, and stored in Amazon OpenSearch Serverless.

**Question-answering flow:**

1. The user enters a question in the React interface.
2. The request goes through Amazon API Gateway to Lambda, which calls RetrieveAndGenerate.
3. The question is converted into a vector, similar chunks are found, added to the prompt, and sent to the LLM.
4. The answer and citations are displayed to the user.

![Amazon Bedrock Knowledge Bases Chatbot solution architecture](/images/3-BlogsPosted/post2_1.jpg)

### 4. DEPLOYMENT

1. Enable access to the Titan Embeddings G1 - Text and Claude Instant 1.2 models in Bedrock.
2. Install the AWS CLI, AWS CDK, Node.js 20.x, and Docker.
3. Clone the aws-samples/amazon-bedrock-rag repo, go to the backend folder, run npm install then cdk deploy --context allowedip="x.x.x.x/32". Note the two outputs: APIGatewayUrl and DocsBucketName.
4. Upload Amazon's shareholder letters to the DocsBucketName bucket.
5. Go to the frontend folder, run npm install and npm run start, enter the API Gateway URL, then ask questions.

![CDK BackendStack deployment result](/images/3-BlogsPosted/post2_2.jpg)

### 5. RESULTS

Example: Asking "What is AWS year-over-year revenue in 2022?", the chatbot answers that AWS revenue grew 29%. Thanks to sessionId, the chatbot also understands follow-up questions such as "and, 2021?" without needing the context repeated.

Note: Run cdk destroy to delete the resources after trying it out, to avoid incurring costs.

![Chatbot Q&A result with source citations](/images/3-BlogsPosted/post2_3.jpg)

### 6. CONCLUSION

Amazon Bedrock Knowledge Bases makes it possible to build a serverless RAG system without having to handle chunking, embeddings, or the retrieval infrastructure yourself, so the development team can focus on business logic and user experience.

### REFERENCES

- [AWS: Build a contextual chatbot application using Amazon Bedrock Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/build-a-contextual-chatbot-application-using-knowledge-bases-for-amazon-bedrock/)
- [AWS: Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [GitHub: aws-samples/amazon-bedrock-rag](https://github.com/aws-samples/amazon-bedrock-rag)
- [Original post on AWS Study Group](https://web.facebook.com/groups/awsstudygroupfcj/posts/2370335717064720)