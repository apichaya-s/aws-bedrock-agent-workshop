# Lab 1 - Building agentic workflows with AWS Step Functions
## Introduction
In this lab,
- you will explore agentic workflows and
- how they represent a paradigm shift in AI application development.
- Agentic systems combine the reasoning capabilities of Large Language Models (LLMs) with the ability to interact with external tools and services,
- creating autonomous systems that can plan, decide, and act.
- By leveraging
  - AWS Lambda,
  - AWS Step Functions, and
  - Amazon Bedrock,
- you'll learn how to design orchestration patterns that enable AI to make decisions and execute complex workflows across multiple services.

## What you will build
You'll create a Social Media Agent designed to repurpose long-form content across multiple social media channels. This agent will:

- Process technical blog posts and whitepapers that contain complex product announcements, technical specifications, or industry analyses
- Dynamically determine the optimal transformation strategy based on content analysis using Amazon Bedrock's tool use capabilities
- Orchestrate a specialized toolchain tailored for marketing content transformation:
  - Content Summarizer: Extracts key technical points and business value propositions from dense technical documentation
  - Tone Adapter: Transforms technical language into platform-appropriate messaging (LinkedIn professional tone, Twitter conversational style, etc.)
  - Post Writer: Creates platform-optimized content with appropriate character limits, hashtag strategies, and call-to-action elements
- The agent will follow an intelligent loop pattern to reason about the content, decide which tools to use, and create engaging social media posts tailored to your specifications.

## Agent Flow (1 steps)

```
user > orchestrator (lambda lab1-social-media-agent)
  > LLM (make decision to call tools)
  > Tool 1 > lambda lab1-content-summarizer (LLM)
  > Tool 2 > lambda lab1-tone-adapter (LLM)
  > Tool 3 > lambda lab1-post-writer (LLM)
  > LLM (summarized responses and return)
```

## Learning Objectives
After completing this module, you will be able to:

- Implement tool use (function calling) with Amazon Bedrock models
- Build orchestrated workflows using AWS Step Functions to coordinate AI and external systems
- Design conversational AI solutions that can take actions on behalf of users
- Create serverless applications that combine multiple AWS services for practical use cases
- Understand the differences between code-based and workflow-based agent orchestration
- Implement the agent loop pattern for continuous reasoning and tool execution

## Module 2 - Coding an Agent with Tool Use
To test the agent you will ask it to create a social media post using a peculiar tone (mythical) from the Amazon Bedrock announcement blog.

Navigate to the Lambda console
- Open the function lab1-social-media-agent
- In the Test tab, create a new event; declare the test name, enter event input blog post content in JSON and click Test


```
{"prompt": "Please create a social media post using a mythical tone: This April, we announced Amazon Bedrock as part of a set of new tools for building with generative AI on AWS. Amazon Bedrock is a fully managed service that offers a choice of high-performing foundation models (FMs) from leading AI companies, including AI21 Labs, Anthropic, Cohere, Stability AI, and Amazon, along with a broad set of capabilities to build generative AI applications, simplifying the development while maintaining privacy and security.\n\nToday, I’m happy to announce that Amazon Bedrock is now generally available! I’m also excited to share that Meta’s Llama 2 13B and 70B parameter models will soon be available on Amazon Bedrock.\n\nAmazon Bedrock’s comprehensive capabilities help you experiment with a variety of top FMs, customize them privately with your data using techniques such as fine-tuning and retrieval-augmented generation (RAG), and create managed agents that perform complex business tasks—all without writing any code. Check out my previous posts to learn more about agents for Amazon Bedrock and how to connect FMs to your company’s data sources.\n\nNote that some capabilities, such as agents for Amazon Bedrock, including knowledge bases, continue to be available in preview. I’ll share more details on what capabilities continue to be available in preview towards the end of this blog post.\n\nSince Amazon Bedrock is serverless, you don’t have to manage any infrastructure, and you can securely integrate and deploy generative AI capabilities into your applications using the AWS services you are already familiar with.\n\nAmazon Bedrock is integrated with Amazon CloudWatch and AWS CloudTrail to support your monitoring and governance needs. You can use CloudWatch to track usage metrics and build customized dashboards for audit purposes. With CloudTrail, you can monitor API activity and troubleshoot issues as you integrate other systems into your generative AI applications. Amazon Bedrock also allows you to build applications that are in compliance with the GDPR and you can use Amazon Bedrock to run sensitive workloads regulated under the U.S. Health Insurance Portability and Accountability Act (HIPAA).\n\nGet Started with Amazon Bedrock:\n    You can access available FMs in Amazon Bedrock through the AWS Management Console, AWS SDKs, and open-source frameworks such as LangChain.\n\nIn the Amazon Bedrock console, you can browse FMs and explore and load example use cases and prompts for each model. First, you need to enable access to the models. In the console, select Model access in the left navigation pane and enable the models you would like to access. Once model access is enabled, you can try out different models and inference configuration settings to find a model that fits your use case.\n\nData Privacy and Network Security:\n    With Amazon Bedrock, you are in control of your data, and all your inputs and customizations remain private to your AWS account. Your data, such as prompts, completions, and fine-tuned models, is not used for service improvement. Also, the data is never shared with third-party model providers.\n\nYour data remains in the Region where the API call is processed. All data is encrypted in transit with a minimum of TLS 1.2 encryption. Data at rest is encrypted with AES-256 using AWS KMS managed data encryption keys. You can also use your own keys (customer managed keys) to encrypt the data.\n\nYou can configure your AWS account and virtual private cloud (VPC) to use Amazon VPC endpoints (built on AWS PrivateLink) to securely connect to Amazon Bedrock over the AWS network. This allows for secure and private connectivity between your applications running in a VPC and Amazon Bedrock.\n\nGovernance and Monitoring:\n    Amazon Bedrock integrates with IAM to help you manage permissions for Amazon Bedrock. Such permissions include access to specific models, playground, or features within Amazon Bedrock. All AWS-managed service API activity, including Amazon Bedrock activity, is logged to CloudTrail within your account.\n\nAmazon Bedrock emits data points to CloudWatch using the AWS/Bedrock namespace to track common metrics such as InputTokenCount, OutputTokenCount, InvocationLatency, and (number of) Invocations. You can filter results and get statistics for a specific model by specifying the model ID dimension when you search for metrics. This near real-time insight helps you track usage and cost (input and output token count) and troubleshoot performance issues (invocation latency and number of invocations) as you start building generative AI applications with Amazon Bedrock.\n\nBilling and Pricing Models:\n    Here are a couple of things around billing and pricing models to keep in mind when using Amazon Bedrock:\n\nBilling – Text generation models are billed per processed input tokens and per generated output tokens. Text embedding models are billed per processed input tokens. Image generation models are billed per generated image.\n\nPricing Models – Amazon Bedrock oﬀers two pricing models, on-demand and provisioned throughput. On-demand pricing allows you to use FMs on a pay-as-you-go basis without having to make any time-based term commitments. Provisioned throughput is primarily designed for large, consistent inference workloads that need guaranteed throughput in exchange for a term commitment. Here, you specify the number of model units of a particular FM to meet your application’s performance requirements as deﬁned by the maximum number of input and output tokens processed per minute. For detailed pricing information, see Amazon Bedrock Pricing."}
```

## Module 3 - Understanding Step Functions
### Code-based vs workflow-based Agent orchestration
When building AI agents, you have two main ways to control how they work:

- The first is code-based orchestration where you write all the logic in your application code that handles the agent's thinking, tool use, and memory. This gives you full control and keeps everything simple since all the logic stays in one place. You can implement exactly what you need without learning new tools or services. However, you must build everything yourself - including error handling, state tracking, and monitoring. Additionally, using a compute service like Lambda might not be ideal since you're paying for compute time while the agent function sits idle waiting for tool responses.

- Many teams start with code-based orchestration and transition to workflow-based solutions as their agents become more sophisticated. In workflow-based orchestration, rather than writing imperative code that dictates agent behavior, you define the agent's actions at each step and let the workflow engine manage the execution details. This declarative approach offers several key advantages. The workflow engine automatically manages state transitions and provides built-in error handling and retry mechanisms. It can efficiently pause execution while waiting for external responses, leading to reduced compute costs. This approach improves scalability and simplify maintenance of your agent.

### Why Step Functions?
AWS Step Functions  is the perfect solution for orchestrating interactions between models, tools, and users. It provides a visual workflow service that simplifies complex request-response patterns through an intuitive interface. By allowing you to build and visualize workflows graphically, Step Functions makes it easier to manage complex chains of interactions and monitor their execution in real-time. As a serverless service, it eliminates concerns about infrastructure maintenance, version management, and scalability. The platform offers robust capabilities to handle sophisticated business logic and conditional branching in your workflows. Step Functions directly integrates with over 11,000 AWS APIs across 200+ services, including Amazon Bedrock.

### Create the Step Functions workflow
In this section, you will build and run a Step Functions workflow to invoke Amazon Bedrock API.

- Open the Step Functions console
- Create a State Machine using Blank template.
- Enter State machine name as lab1-sfn-hello-world
- Leave the workflow type as Standard and click Continue
- Explore the visual designer studio. On the left, you see Actions, Flow and Patterns. You can search for actions, drag and drop them in the middle section, graphical designer layout. On the right, you see the options to configure the steps as you work on them. You can switch to different views such as code, config and design using the tab at the top.

- In the design mode, the left panel, under Actions tab search for Converse
- Drag and drop the Amazon Bedrock Runtime Converse to the designer canvas
- Click at the Amazon Bedrock Runtime Converse in designer canvas, in the right panel, under Arguments & Output tab update the below code under Arguments section
```
{
  "ModelId": "us.amazon.nova-lite-v1:0",
  "Messages": [
    {
      "Role": "user",
      "Content": [
        {
          "Text": "What is Amazon Bedrock Converse API?"
        }
      ]
    }
  ]
}
```

- In the Config mode, This page allows you to configure workflow name, IAM role, and logging etc.
- Under Permissions, choose the execution role prefixed with lab1-sfn-StepFunctionsExecutionRole
- Click Create on the top right

### Run the workflow
- Click Execute on the top right
- Do not change anything in the input and click Start execution. stepfn-bedrock
- Select Converse task in the execution and explore the State Output

## Module 4 - Agent Orchestration with AWS Step Functions
In this section you will explore how to use AWS Step function for agent orchestration and test the workflow. It recreates the Social Media Agent described in Module 2 leveraging the same tools, but using Step Functions for agent orchestration.

Architecture Overview
Let's explore the Step Function agent workflow. This architecture creates a conversational agent that can iteratively process content through multiple specialized tools before delivering a final response, all while maintaining conversation context.

- Navigate to AWS Step Functions  in your AWS Console.
- Select the lab1-social-media-agent-sfn state machine.
- Click on Edit and you will see the below architecture.
state machine

```
user > step function lab1-social-media-agent-sfn
  > lambda lab1-bedrock-integration > LLM (make decision to call tools)
  > choice : use tool >
    > use tool > get tool
    > pass state > return (end)
  > choice : get tool
    > Tool 1 > lambda lab1-content-summarizer (LLM)
    > Tool 2 > lambda lab1-tone-adapter (LLM)
    > Tool 3 > lambda lab1-post-writer (LLM)
  > pass state
    > lambda lab1-bedrock-integration > LLM (summarized responses)
```

Testing the Step function agent:
- Click Execute in the top-right and provide the following input:

```
{"prompt": "Please create a social media post using a mythical tone: This April, we announced Amazon Bedrock as part of a set of new tools for building with generative AI on AWS. Amazon Bedrock is a fully managed service that offers a choice of high-performing foundation models (FMs) from leading AI companies, including AI21 Labs, Anthropic, Cohere, Stability AI, and Amazon, along with a broad set of capabilities to build generative AI applications, simplifying the development while maintaining privacy and security.\n\nToday, I’m happy to announce that Amazon Bedrock is now generally available! I’m also excited to share that Meta’s Llama 2 13B and 70B parameter models will soon be available on Amazon Bedrock.\n\nAmazon Bedrock’s comprehensive capabilities help you experiment with a variety of top FMs, customize them privately with your data using techniques such as fine-tuning and retrieval-augmented generation (RAG), and create managed agents that perform complex business tasks—all without writing any code. Check out my previous posts to learn more about agents for Amazon Bedrock and how to connect FMs to your company’s data sources.\n\nNote that some capabilities, such as agents for Amazon Bedrock, including knowledge bases, continue to be available in preview. I’ll share more details on what capabilities continue to be available in preview towards the end of this blog post.\n\nSince Amazon Bedrock is serverless, you don’t have to manage any infrastructure, and you can securely integrate and deploy generative AI capabilities into your applications using the AWS services you are already familiar with.\n\nAmazon Bedrock is integrated with Amazon CloudWatch and AWS CloudTrail to support your monitoring and governance needs. You can use CloudWatch to track usage metrics and build customized dashboards for audit purposes. With CloudTrail, you can monitor API activity and troubleshoot issues as you integrate other systems into your generative AI applications. Amazon Bedrock also allows you to build applications that are in compliance with the GDPR and you can use Amazon Bedrock to run sensitive workloads regulated under the U.S. Health Insurance Portability and Accountability Act (HIPAA).\n\nGet Started with Amazon Bedrock:\n    You can access available FMs in Amazon Bedrock through the AWS Management Console, AWS SDKs, and open-source frameworks such as LangChain.\n\nIn the Amazon Bedrock console, you can browse FMs and explore and load example use cases and prompts for each model. First, you need to enable access to the models. In the console, select Model access in the left navigation pane and enable the models you would like to access. Once model access is enabled, you can try out different models and inference configuration settings to find a model that fits your use case.\n\nData Privacy and Network Security:\n    With Amazon Bedrock, you are in control of your data, and all your inputs and customizations remain private to your AWS account. Your data, such as prompts, completions, and fine-tuned models, is not used for service improvement. Also, the data is never shared with third-party model providers.\n\nYour data remains in the Region where the API call is processed. All data is encrypted in transit with a minimum of TLS 1.2 encryption. Data at rest is encrypted with AES-256 using AWS KMS managed data encryption keys. You can also use your own keys (customer managed keys) to encrypt the data.\n\nYou can configure your AWS account and virtual private cloud (VPC) to use Amazon VPC endpoints (built on AWS PrivateLink) to securely connect to Amazon Bedrock over the AWS network. This allows for secure and private connectivity between your applications running in a VPC and Amazon Bedrock.\n\nGovernance and Monitoring:\n    Amazon Bedrock integrates with IAM to help you manage permissions for Amazon Bedrock. Such permissions include access to specific models, playground, or features within Amazon Bedrock. All AWS-managed service API activity, including Amazon Bedrock activity, is logged to CloudTrail within your account.\n\nAmazon Bedrock emits data points to CloudWatch using the AWS/Bedrock namespace to track common metrics such as InputTokenCount, OutputTokenCount, InvocationLatency, and (number of) Invocations. You can filter results and get statistics for a specific model by specifying the model ID dimension when you search for metrics. This near real-time insight helps you track usage and cost (input and output token count) and troubleshoot performance issues (invocation latency and number of invocations) as you start building generative AI applications with Amazon Bedrock.\n\nBilling and Pricing Models:\n    Here are a couple of things around billing and pricing models to keep in mind when using Amazon Bedrock:\n\nBilling – Text generation models are billed per processed input tokens and per generated output tokens. Text embedding models are billed per processed input tokens. Image generation models are billed per generated image.\n\nPricing Models – Amazon Bedrock oﬀers two pricing models, on-demand and provisioned throughput. On-demand pricing allows you to use FMs on a pay-as-you-go basis without having to make any time-based term commitments. Provisioned throughput is primarily designed for large, consistent inference workloads that need guaranteed throughput in exchange for a term commitment. Here, you specify the number of model units of a particular FM to meet your application’s performance requirements as deﬁned by the maximum number of input and output tokens processed per minute. For detailed pricing information, see Amazon Bedrock Pricing."}
```

- Select Start Execution and wait until the execution is completed.
- Once the execution is completed, all designed blocks will be green
- To verify the result, Select Execution input and output tab and check the State Output Workflow Output

