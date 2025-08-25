# Lab 2 - Building agents with Strands Agents SDK
In this workshop, you'll learn common patterns for agents on AWS using open source agent frameworks and managed services. In this Lab you're going to learn how to build Agents with Strands Agents.

**Strands Agents** is a simple-to-use, code-first framework for building agents. Strands Agents is lightweight and production-ready, supporting many model providers and deployment targets.

As seen in the diagram below, an agent interacts with a Foundation Model and tools in a loop until it completes the task provided by the prompt.

To define an agent with the Strands Agents SDK, you define these three components in code:

- Model: Strands offers flexible model support. You can use any model in Amazon Bedrock that supports tool use and streaming, a model from Anthropic’s Claude model family through the Anthropic API, a model from the Llama model family via Llama API, Ollama for local development, and many other model providers such as OpenAI through LiteLLM. You can additionally define your own custom model provider with Strands.
- Tools: You can choose from thousands of published Model Context Protocol (MCP) servers to use as tools for your agent. Strands also provides 20+ pre-built example tools, including tools for manipulating files, making API requests, and interacting with AWS APIs. You can easily use any Python function as a tool, by simply using the Strands @tool decorator.
- Prompt: You provide a natural language prompt that defines the task for your agent, such as answering a question from an end user. You can also provide a system prompt that provides general instructions and desired behavior for the agent.

## What you'll build
In this Lab you are going to build a travel agent that will suggest flight options and provide weather forecasts for your trip. You're going to build an agent step-by-step with the following features:

- Defining a system prompt to shape the agent's behavior.
- Adding a local tool to your agent, allowing it to retrieve flights from a mock database.
- Deploying your Agent on AWS Lambda

That's enough to get started, but after that, you'll add more features and learn Strands concepts such as:

- Integrating with a weather API via HTTP to get a weather forecast for your destination
- Adding session memory so your agent is aware of all the past messages in your conversation

Of course, there are many additional exciting features you can build with your agents such as MCP server integration and streaming responses. We'll continue to add more content to this workshop, so stay tuned for updates.


## Final Architecture
```
user > lambda strands-travel-agent
  > get_session_history() < dynamodb
  > LLM (make decision to call tools)
  > Tool 1 > flight_search() > local info
  > Tool 2 > http_request() > internet
  > update_session_history() > dynamodb
```

## Module 1 - Building the agent
In this module you will deploy an Agent built with Strands on AWS Lambda and test it.

- Navigate to the AWS Lambda Console and open on the strands-travel-agent function
- Paste the code below into your Lambda code editor
- Deploy the code updates using the blue Deploy button on the left side of the editor.

The code is composed of the following:
- Import the Strands Agents dependencies
- The TRAVEL_AGENT_PROMPT sets up how the travel agent should behave and the tools it should use
- The travel agent has a local "tool" simulating a simple flight search query. In a production scenario, this query would go to a real database system
The main part (called the handler) handles the incoming event payload for the Lambda function and returns a response. In this case, the event payload is the user's question and the response is the travel agent's response. The agent object is configured with the TRAVEL_AGENT_PROMPT and the flight_search tool
This Agent uses a Foundation model on Amazon Bedrock to generate a response for the user. The Strands SDK simplifies the experience of integrating with Amazon Bedrock. For customization options on the Amazon Bedrock integration, see the Strands documentation

```
from strands import Agent, tool
from typing import Dict, Any

# Define a travel-focused system prompt
TRAVEL_AGENT_PROMPT = """You are a travel assistant that can help customers book their travel.

If a customer wants to book their travel, assist them with flight options for their destination.

Use the flight_search tool to provide flight carrier choices for their destination.

Provide the users with a friendly customer support response that includes available flights for their destination.

"""

@tool
def flight_search(city: str) -> dict:
    """Get available flight options to a city.

    Args:
        city: The name of the city
    """
    flights = {
        "Atlanta": [
            "Delta Airlines",
            "Spirit Airlines"
        ],
        "Seattle": [
            "Alaska Airlines",
            "Delta Airlines"
        ],
        "New York": [
            "United Airlines",
            "JetBlue"
        ]
    }
    return flights[city]


# The handler function signature `def handler(event, context)` is what Lambda
# looks for when invoking your function.
def handler(event: Dict[str, Any], _context) -> str:
    travel_agent = Agent(
        system_prompt=TRAVEL_AGENT_PROMPT,
        tools=[flight_search],
    )

    response = travel_agent(event.get('prompt'))
    return str(response)
```

### Testing
In order to test the agent with a basic prompt, let's use the Lambda test payload feature to pass a travel question to the agent and see its response.

Click on the Test tab above the code editor.
Event name: Test
Event JSON:
```
{
    "prompt": "Can you tell me travel options to Seattle?"
}
```

Leave the rest of the fields as-is, click Save and Test.
You should see the agent's response about the flight options to Seattle show up.
The response will look similar to the following:
```
Great news! I found a couple of flight options for your trip to Seattle:

Alaska Airlines
Delta Airlines
Both carriers offer flights to Seattle. Would you like me to help you further with booking a specific flight, or do you need any additional information about these airlines, such as pricing, schedules, or amenities? I'm here to assist with planning your Seattle trip!
```

## Module 2 - Integration with external APIs
In this module, you'll learn how to update your agent to add new functionality. We'll update the agent in two ways:

- Provide weather forecasts for the destination
- Use a different Foundation Model in the Agent
- Integrating your Strands Agent with external data sources via HTTP requests helps unlock a wide variety of use cases for your customers. You can use a similar approach to build agents for internal databases, APIs, or SaaS applications.

### Updating the agent
- We want to provide the users with weather information for their travel destination. We can retrieve the weather at the destinations with a call from our agent to the National Weather Service API
- We have to update the TRAVEL_AGENT_PROMPT to describe the new behavior we want from our agent, in this case, including weather forecasts as part of the response
- We add the built-in tool, http_request from the strands-tools library in the agent configuration
- Deploy the code updates using the blue Deploy button on the left side of the editor.
- We can test the new functionality with the same method as before

```
from strands import Agent, tool
from strands_tools import http_request
from typing import Dict, Any

# Define a travel-focused system prompt
TRAVEL_AGENT_PROMPT = """You are a travel assistant that can help customers book their travel.

If a customer wants to book their travel, assist them with flight options for their destination and provide them with information about the weather.

Use the flight_search tool to provide flight carrier choices for their destination.

You can provide information about the weather with the following:
1. Make HTTP requests to the National Weather Service API
2. Process and display weather forecast data
3. Provide weather information for locations in the United States
4. The Seattle zip code value is 98101 and the latitude and longitude coordinates are 47.6061° N, 122.3328° W
5. First get the coordinates or grid information using https://api.weather.gov/points/{latitude},{longitude} or https://api.weather.gov/points/{zipcode}
6. Then use the returned forecast URL to get the actual forecast
When displaying responses:
- Format weather data in a human-readable way
- Highlight important information like temperature, precipitation, and alerts
- Handle errors appropriately
- Convert technical terms to user-friendly language

Always explain the weather conditions clearly and provide context for the forecast.

Provide the users with a friendly customer support response that includes available flights and the weather for their destination.

"""

@tool
def flight_search(city: str) -> dict:
    """Get available flight options to a city.

    Args:
        city: The name of the city
    """
    flights = {
        "Atlanta": [
            "Delta Airlines",
            "Spirit Airlines"
        ],
        "Seattle": [
            "Alaska Airlines",
            "Delta Airlines"
        ],
        "New York": [
            "United Airlines",
            "JetBlue"
        ]
    }
    return flights[city]


# The handler function signature `def handler(event, context)` is what Lambda
# looks for when invoking your function.
def handler(event: Dict[str, Any], _context) -> str:
    travel_agent = Agent(
        system_prompt=TRAVEL_AGENT_PROMPT,
        tools=[flight_search, http_request],
    )

    response = travel_agent(event.get('prompt'))
    return str(response)
```

### Updating the Foundation Model
Configuring your agent to use a specific Foundation Models  is as easy as passing in the model id when you create the Agent. Use cases for using different Foundation Models include response quality, cost optimization, and latency. We suggest evaluating Foundation Models based on your desired behavior and cost requirements.

```
travel_agent = Agent(
    model="us.amazon.nova-lite-v1:0",
    system_prompt=TRAVEL_AGENT_PROMPT,
    tools=[flight_search, http_request]
)
```

If you've updated the Foundation Model, remember to deploy the code updates using the blue Deploy button on the left side of the editor.

### Testing
In order to test the agent with a prompt, let's use the Lambda test payload feature to pass a travel question to the agent and see its response.

Click on the Test tab above the code editor.
Event name: Test
Event JSON:
```
{
    "prompt": "Can you tell me travel options to Seattle?"
}
```

Leave the rest of the fields as-is, click Save and Test
You should see the agent's response about the flight options to Seattle and a weather forecast in the response

## Module 3 - Adding agent memory
To create more natural conversations, your Strands Agent needs to remember past interactions with users. This is achieved through session management, where each conversation is tracked using a unique session ID.

Here's how it works:

- Each conversation gets a unique session ID that you specify when calling the agent
- Using the same session ID across multiple requests maintains continuity in the conversation
- The agent can access previous context to provide more relevant responses
- Store conversation histories in an external database rather than keeping them in memory. This ensures:

  - Data persistence across chat sessions
  - Scalability for multiple conversations
  - Better data recovery options
  - The stored conversation history helps the agent understand context and respond more naturally, similar to how humans remember previous parts of a conversation.

You can update the Lambda function with the following code to store and retrieve session memory from Amazon DynamoDB.

```
from strands import Agent, tool
from strands_tools import http_request
from typing import Dict, Any
import boto3
import os
import json
ddb = boto3.resource('dynamodb')
agent_state_table = ddb.Table(os.environ['SESSIONS_TABLE'])

def get_session_history(user_id):
    ddb_response = agent_state_table.get_item(Key={'sessionID': user_id})
    item = ddb_response.get('Item')
    if item:
        messages=json.loads(item['state'])
    else:
        messages = []

    print(f"messages={messages}")
    return messages

def update_session_history(user_id, messages):
    agent_state_table.put_item(Item={
        'sessionID': user_id,
        'state': json.dumps(messages),
    })

# Define a travel-focused system prompt
TRAVEL_AGENT_PROMPT = """You are a travel assistant that can help customers book their travel.

If a customer wants to book their travel, assist them with flight options for their destination and provide them with information about the weather.

Use the flight_search tool to provide flight carrier choices for their destination.

You can provide information about the weather with the following:
1. Make HTTP requests to the National Weather Service API
2. Process and display weather forecast data
3. Provide weather information for locations in the United States
4. The Seattle zip code value is 98101 and the latitude and longitude coordinates are 47.6061° N, 122.3328° W
5. First get the coordinates or grid information using https://api.weather.gov/points/{latitude},{longitude} or https://api.weather.gov/points/{zipcode}
6. Then use the returned forecast URL to get the actual forecast
When displaying responses:
- Format weather data in a human-readable way
- Highlight important information like temperature, precipitation, and alerts
- Handle errors appropriately
- Convert technical terms to user-friendly language

Always explain the weather conditions clearly and provide context for the forecast.

Provide the users with a friendly customer support response that includes available flights and the weather for their destination.

"""

@tool
def flight_search(city: str) -> dict:
    """Get available flight options to a city.

    Args:
        city: The name of the city
    """
    flights = {
        "Atlanta": [
            "Delta Airlines",
            "Spirit Airlines"
        ],
        "Seattle": [
            "Alaska Airlines",
            "Delta Airlines"
        ],
        "New York": [
            "United Airlines",
            "JetBlue"
        ]
    }
    return flights[city]


# The handler function signature `def handler(event, context)` is what Lambda
# looks for when invoking your function.
def handler(event: Dict[str, Any], _context) -> str:
    session_history = get_session_history(event["user"]["session_id"])
    travel_agent = Agent(
        model="us.amazon.nova-lite-v1:0",
        system_prompt=TRAVEL_AGENT_PROMPT,
        tools=[flight_search, http_request],
        messages=session_history
    )
    response = travel_agent(event.get('prompt'))
    update_session_history(event["user"]["session_id"], session_history)
    return str(response)
```

Testing your Agent's memory
In order to test the agent with a prompt, let's use the Lambda test payload feature to pass a travel question to the agent and see its response.

Test with the following event JSON:
```
{
    "prompt": "Can you tell me travel options to Seattle?",
    "user": {
        "session_id": "123"
    }
}
```

You should see the agent's response about the flight options to Seattle and weather forecast show up.
Test with the following event JSON:
```
{
    "prompt": "Can you tell me some local things to do?",
    "user": {
        "session_id": "123"
    }
}
```

You should see the agent's response include local attractions in Seattle. Note, we did not specify that Seattle was the destination. Providing the agent with memory of the session enables it to answer follow up queries that reference previous messages in the conversation.
