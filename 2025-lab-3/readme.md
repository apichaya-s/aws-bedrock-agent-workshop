# Lab 3 - Building agents on Amazon Bedrock Agents
Estimated Duration: 45 minutes
Introduction
In this lab,
- you will learn how to build AI agents using Amazon Bedrock to create an AI solution for travel planning.
- You will start by understanding the core components of Amazon Bedrock agents, learning how to create and configure your first AI agent.
- As you progress, building on these fundamentals, you will then explore how to develop a collaborative multi-agent system, where three specialized agents work together to provide the travel planning solution.

## What you will build
You'll create three interconnected AI agents:

Flight Agent

- Handles flight-related queries
- Searches available flights based on criteria
- Provides pricing information
- Manages booking operations

Weather Agent

- Fetches weather forecasts for destinations
- Provides weather-based travel recommendations

Travel Agent

- Acts as the supervisor for the Flight and Weather agents
- Manages communication between agents
- Processes user requests and orchestrates responses
- Makes final recommendations based on input from other agents

## Learning Objectives
After completing this module, you will be able to:

- Build specialized AI agents using Amazon Bedrock that can understand and process natural language requests
- Integrate Amazon Bedrock agents with Lambda to fulfill user requests
- Implement multi-agent communication patterns
- Test and interact with your AI agent through the Amazon Bedrock console and a chatbot application

## Module 1 - Building your first agent
In this module, you'll create an AI agent to handle flight-related operations using Amazon Bedrock by leveraging the following capabilities:

- Flight Search - Helps users search for available flights based on their preferences
- Flight Booking - Helps users in booking a flight
- Flight Cancellation - Helps users to cancel an existing booking

The flight agent is composed by the following components:

- Amazon Bedrock: Hosting the agent AI model
- AWS Lambda: Execute the business rules and serve as an integration layer
- Flight Service: An external REST API providing flight management capabilities

### Architecture
```
user > bedrock agent
  > action group > lambda bedrock-flight-agent
  > action group 1: Flight Search(origin,destination,departureDate,returnDate) > api gateway (rest api: GET) > lambda api-flight-search > random info
  > action group 2: Flight Booking(flightId) > api gateway (rest api: POST) > lambda api-flight-booking > random info
  > action group 3: Flight Cancellation(flightId) > api gateway (rest api: DELETE) > lambda api-flight-cancellation > mock info
```

### Create the Agent
Let's start by building our first agent using Amazon Bedrock!

- Navigate to the Amazon Bedrock console
- In the left navigation pane, click Agents
- Click Create agent
- For Name, enter flight-agent
- For Description, enter Enable flight management activities such as searching, booking, and canceling flights
- Leave the rest as default and click Create

Customize the Agent
- Under the Agent details section:
- For Agent resource, select Use an existing service role and enter the role prefixed with lab3-bedrock-BedrockAgentRole
- In the Select model dropdown, select Amazon - Nova Lite 1.0 and click Apply
- For Instructions for the Agent, enter:
```
You are a flight booking specialist with expertise in finding and managing flights based on user preferences. Your task is to search for available flights, book flights, and cancel reservations as needed. When searching for flights, consider the user’s preferred origin, destination, departure, and return dates, and any specified preferences such as airline or price range. When booking a flight, ensure the correct flight details are used and confirm the reservation. When canceling a flight, verify the confirmation details before processing the request. Ensure all responses are clear, accurate, and optimized for a seamless travel booking experience.
```
- Click Save on the top

Configure Action Group
- In the Action groups section, click Add
- For Action group name, enter FlightManagement
- For Action group invocation, select Select an existing Lambda function
- In the Lambda function dropdown, select bedrock-flight-agent
- Create the following action group functions:

Action group function 1: Flight Search
- Create the flight search operation in the existing Action group function
- For Name, enter FlightSearch
- For Description, enter Search for available flights
- Define the following parameters for the function:
```
Parameter	Description	Type	Required
origin	origin airport code	String	True
destination	destination airport code	String	True
departureDate	departure date in ISO 8601 format	String	True
returnDate	return date in ISO 8601 format	String	True
```

Action group function 2: Flight Booking
- Click Add action group function to create the flight booking operation
- For Name, enter FlightBooking
- For Description, enter Book a flight
- Define the following parameters for the function:
```
Parameter	Description	Type	Required
flightId	unique flight identifier	String	True
```
Action group function 3: Flight Cancellation
- Click Add action group function to create the flight cancellation operation
- For Name, enter FlightCancellation
- For Description, enter Cancel a flight
- Define the following parameters for the function:
```
Parameter	Description	Type	Required
flightId	flight confirmation identifier	String	True
```

Deploying the agent
Save the configuration and prepare the agent for testing:

- Click Create to save the action group
- Click Save and exit to save the agent
- In the Test panel at the right, click Prepare alias
- In the Aliases section, click Create
- For Alias name, enter dev
- Click Create alias alias
- To deploy your agent, you must create an alias . Aliases are important because:

  - They provide a stable reference point for your agent
  - They allow you to manage different versions of your agent
  - They enable you to deploy updates without changing integration points
  - Understanding action fulfilment with AWS Lambda

Now let's review how to use Lambda to fulfill the agent actions. Note, this is the same function referenced when we configured the Action group.

When Amazon Bedrock invokes the Lambda function specified in the action group, it provides as input event the user prompt and relevant metadata to execute action. The detailed API schema can be found in Bedrock documentation.

Here is an example of input event for the FlightSearch action you have just created.

```
{
  messageVersion: '1.0',
  function: 'FlightSearch',
  parameters: [
    { name: 'returnDate', type: 'String', value: '2025-04-02' },
    { name: 'origin', type: 'String', value: 'SFO' },
    { name: 'destination', type: 'String', value: 'LAX' },
    { name: 'departureDate', type: 'String', value: '2025-04-01' }
  ],
  sessionId: '1461a049-e61a-4c9c-be1c-3df576712d69',
  agent: {
    name: 'flight-agent',
    version: '1',
    id: 'Z7FHURX5OS',
    alias: 'QO3FYAYSXN'
  },
  actionGroup: 'FlightManagement',
  sessionAttributes: {},
  promptSessionAttributes: {},
  inputText: 'Please search for round-trip flights from SFO to LAX departing on April 1st and returning April 2nd.'
}
```

To execute the action, we will first parse the input parameters reading event.parameters property.

```
const parameters = {};
for(const parameter of event.parameters) {
    parameters[parameter.name] = parameter.value;
}
```

Next, we identify which action should be performed based on event.function property and route the request to the appropriate business method. Note that this is necessary as an action group can have multiple actions.

```
let result;

switch (event.function) {
  case 'FlightSearch':
    const search = {
        origin: parameters.origin,
        destination: parameters.destination,
        departureDate: parameters.departureDate,
        returnDate: parameters.returnDate
    };
    console.log('Searching flight: ', search);
    result = await flightSearch(search);

    break;

  case 'FlightBooking':
    const flight = {
        id: parameters.flightId
    };
    console.log('Reserving flight: ', flight);
    result = await flightBook(flight);

    break;

  case 'FlightCancellation':
    const reserve = {
        confirmation: parameters.confirmation
    };
    console.log('Cancelling flight: ', reserve);
    result = await flightCancel(reserve);

    break;

  default:
    throw new Error('Function not supported');
}
```

Finally, we wrap the result in the format  expected by the Amazon Bedrock agent and return the response.

```
console.log('Result: ', result);

const response = {
    messageVersion: event.messageVersion,
    response: {
        actionGroup: event.actionGroup,
        function: event.function,
        functionResponse: {
            responseBody: {
                'TEXT': {
                    body: JSON.stringify(result)
                }
            }
        }
    }
};

return response;
```

In the business method implementation, you can execute any custom logic required to fulfill the action, such as integration with other AWS services or external services. For the Flight Agent implementation, we will invoke an external API. To review the full implementation, navigate to the Lambda console  and check out the bedrock-flight-agent function code.

### Testing the Agent with Amazon Bedrock console
In the Test panel at the right:

Enter the following prompt and click Run
```
What flight options do I have from SFO to JFK departing on June 5th and returning 10th?
```
The agent should respond with a list of available flight options, similar to the one below:
```
I found 3 flight options for your SFO to JFK round trip:

Delta Airlines - $500
United Airlines - $450
American Airlines - $400 Would you like to book one of these flights?
```

Let the agent know the know which one you want to proceed
```
Let's book the cheapest one
```

It should confirm the flight for you
```
Your flight has been successfully booked. The booking locator code is UXLF71. Safe travels!
```

## Module 2 - Building a Multi-Agent Solution
### Introduction
In this module, you will build a comprehensive multi-agent solution for travel planning using Amazon Bedrock Agents. Multi-agent systems represent a powerful approach where specialized AI agents collaborate to solve complex problems that would be difficult for a single agent to handle effectively.

### What You Will Build
You'll work with three specialized agents that collaborate to create a comprehensive travel planning solution:

- Flight Agent - You'll leverage the existing Flight Agent that you built in the previous module, which handles flight searches, bookings, and cancellations
- Weather Agent - You'll build a new Weather Agent that provides weather forecasts and historical data for travel destinations
- Travel Agent - You'll create a supervisor agent that coordinates between the specialized agents and provides comprehensive travel recommendations

### Multi-Agent Architecture
```
user > CloudFront > cognito login > s3 chatbot > appsync (graphQL, websocket) bedrock-agent-api > lambda appsync-bedrock-resolver >  (supervisor) bedrock agent travel-agent >>
  > multi-agent flight-agent
  > multi-agent weather-agent
```

### Benefits of the Multi-Agent Approach
- Specialization: Each agent focuses on a specific domain, allowing for deeper expertise
- Modularity: Agents can be developed, tested, and updated independently
- Scalability: New capabilities can be added by creating additional specialized agents
- Improved User Experience: Users interact with a single interface while benefiting from multiple specialized systems

Let's start by building the Weather Agent!

### Building agent with IaC
In this module, you'll create an agent to handle weather-related operations using Amazon Bedrock by leveraging the following capabilities:

- Weather Forecast - Provide users with real-time or future weather forecast
- Weather History - Provide users with historical weather data

### Agent architecture
The weather agent is composed by the following components:

- Amazon Bedrock: Hosting the agent AI model
- AWS Lambda: Execute the business rules and serve as an integration layer
- Weather Service: An external REST API providing weather information

```
user > appsync bedrock-agent-api  > bedrock agent weather-agent
  > ActionGroups > lambda bedrock-weather-agent
  > action group 1: WeatherForecast(location, date) > api gateway (rest api: GET weather/forecast) > lambda api-weather-forecast > random info, alert info if the day is 1st of the month else undefined
  > action group 2: WeatherHistory(location) > api gateway (rest api: GET weather/history) > lambda api-weather-history(location) > weather months info
```

You will create the Amazon Bedrock agent only. We will provide the other components needed.

### Infrastructure as Code (IaC)
For the Weather Agent, you will use AWS CloudFormation  to create the agent with Infrastructure as Code (IaC) instead of setting it up manually through the console. This approach offers several advantages over using the AWS Console:

- Reproducibility: Easily recreate agents across different environments
- Version control: Track changes to your agent configurations
- Automation: Integrate agent creation into CI/CD pipelines
- Consistency: Ensure consistent configuration across deployments

### Understanding the CloudFormation Template
Let's examine the core parts of CloudFormation template that recreates the weather agent you created before using the console.

Parameters
The template accept as parameter the foundation model ID to use for th agent:
```
Parameters:
  ModelId:
    Type: String
    Default: us.amazon.nova-lite-v1:0
    Description: The foundation model ID to use for the agent
```

Amazon Bedrock agent
The core of the template is the agent definition:

```
  BedrockAgent:
    Type: AWS::Bedrock::Agent
    Properties:
      AgentName: weather-agent
      AgentResourceRoleArn: !ImportValue BedrockAgentRoleArn
      Description: Allow weather data retrieval such as forecasts and historical data
      FoundationModel: !Ref ModelId
      IdleSessionTTLInSeconds: 1800
      Instruction: |
         You are a weather specialist providing clear weather information to help users make informed travel decisions.
         You can assume the airport code based on a city name.
         For weather forecasts, you can provide expected temperature and any extreme weather alerts that could impact travel.
         For historical weather analysis, you can provide average minimum and maximum temperatures and rainfall volume per month.
      ActionGroups:
        - ActionGroupName: WeatherData
          Description: Action group for weather-related operations
          ActionGroupExecutor:
            Lambda: !ImportValue WeatherAgentFunctionArn
          FunctionSchema:
            Functions:
              - Name: WeatherForecast
                Description: Retrieve real-time or future weather forecast for a given location and date
                Parameters:
                  location:
                    Type: string
                    Description: Airport code for the location
                  date:
                    Type: string
                    Description: Date of forecast in ISO 8601 format
              - Name: WeatherHistory
                Description: Retrieve historical weather data for a given location
                Parameters:
                  location:
                    Type: string
                    Description: Airport code for the location
```

Key components of the agent definition:

Basic Properties:

- Name, description, and foundation model
- IAM role for permissions
- Session timeout (30 minutes)

Instructions:

- Positions the agent as a weather insights specialist for travel planning
- Focuses on providing actionable weather data for specific use cases
- Specifies the types of information to include in forecasts and historical analysis

Action Groups:

- Defines the capabilities of the agent
- Specifies the Lambda function that will execute the actions
- Defines the function schema with available operations

Function Schema:

- Defines two functions: WeatherForecast and WeatherHistory
- Specifies the parameters each function requires
- Provides descriptions to help the agent understand when to use each function

Agent alias
The template also creates an alias for the agent:
```
  BedrockAgentAlias:
     Type: AWS::Bedrock::AgentAlias
     Properties:
        AgentAliasName: dev
        AgentId: !GetAtt BedrockAgent.AgentId
        Description: "Development version of the weather agent"
```

### Deploying the agent
To deploy the agent using the CloudFormation template, follow these steps:

- Go to CloudFormation stack > create
- Template: cfn-lab3-weather-agent.yaml
- Stack name: lab3-weather-agent
- Parameter:
  - ModelId: us.amazon.nova-lite-v1:0
- Next untill create

On the CloudFormation console:

- Confirm that you're in the US West 2 (Oregon) region
- The template URL should be pre-populated: cfn-lab3-weather-agent.yaml
- Click Next
- Stack details:
- Stack name: lab3-weather-agent (or choose your preferred name)
- Review the parameters but don't change anything
- Click Next
- Configure stack options:
  - Leave the default settings
  - Check the acknowledgment box for IAM resource creation
  - Click Next
  - Review and create:
- Click Submit

Wait for deployment:

The stack creation will take less than a minute
You can monitor the progress in the CloudFormation console
Once the stack creation is completed you can navigate to the Amazon Bedrock  console, and you'll find a new agent named weather-agent.

agent-list

Testing the weather agent
In the Test panel at the right:

Enter the following prompt and click Run:
```
When’s the best time of year to enjoy the beaches in Miami?
```

The agent should respond with a detailed forecast, including:
```
The best time of year to enjoy the beaches in Miami is during the spring (March to May) and fall (September to November) seasons. During these months, the weather is warm and dry, with average temperatures ranging from the mid-60s to mid-80s Fahrenheit. The lower rainfall during these periods also makes for ideal beach conditions. I would recommend planning your beach vacation in Miami during these times of the year to take advantage of the optimal weather and beach-going experience.
```


### Building a supervisor agent
In this module, you'll create a supervisor agent that orchestrates interactions between the flight and weather agents for comprehensive travel planning.

Prerequisite
Before starting this module, ensure you have completed:

Module 1 - Building your first agent
Module 2 - Building agent with IaC

Create the agent
- Navigate to the Amazon Bedrock console
- In the left navigation pane, click Agents
- Click Create agent
- For Name, enter travel-agent
- For Description, enter Provide comprehensive travel planning through multi-agent collaboration
- Check Enable multi-agent collaboration option
- Click Create
- Customize the agent
- Under the Agent details section:
- For Agent resource, select Use an existing service role and enter the role prefixed with lab3-bedrock-BedrockAgentRole
- In the Select model dropdown, select Anthropic - Claude 3.5 Haiku and click Apply
- For Instructions for the Agent, enter:
  ```
  You are a travel agent organizing seamless trip arrangements by managing multiple specialized agents. Your task is to oversee the travel planning process by coordinating flight bookings and weather insights to ensure a smooth travel experience. When a user requests travel assistance, retrieve flight options based on their preferences, verify weather conditions for the destination, and provide recommendations accordingly. If extreme weather conditions may impact travel, suggest alternative dates or destinations. Ensure that all flight bookings and cancellations are handled efficiently while keeping the traveler informed of any potential disruptions. Your goal is to provide a well-coordinated and stress-free travel experience through effective agent collaboration.
  ```

- Click Save on the top
- Configure multi-agent collaboration
- In the Multi-agent collaboration section, click Edit
- Enable the toggle switch Multi-agent collaboration
- In the Agent collaborator panel add the agents created:

Flight Agent
- In the Collaborator agent dropdown, select flight-agent
- In the Agent alias dropdown, select dev
- For Collaborator name, enter flight-agent
- For Instructions for the Agent, enter Use flight-agent for flight management activities like search, book or cancel a flight

Weather Agent
- In the Collaborator agent dropdown, select weather-agent
- In the Agent alias dropdown, select dev
- For Collaborator name, enter weather-agent
- For Instructions for the Agent, enter Use weather-agent for weather data retrieval such as forecasts and historical weather data
- Saving the changes

Now let's save the configuration and prepare the agent for testing:

- Click Save and exit to save the multi-agent collaboration
- Click Save and exit again to save the travel agent
- In the Test panel at the right, click Prepare
- In the Aliases section, click Create
- For Alias name, enter dev
- Click Create alias
- Testing the travel agent
- Next, you'll use a chatbot application to test the travel agent from a user's perspective.

### Configuring the chatbot application
The chatbot uses a Lambda function called appsync-bedrock-resolver to communicate with the agent, as shown in the architecture. You’ll need to provide your agent’s identification so the function can invoke it properly:

- Take note of the Agent ID: agent id
- Take note of the Alias ID: agent id
- Open the AWS Lambda console
- Locate and open the function named appsync-bedrock-resolver
- Navigate to the Configuration tab and find Environment variables
- Set the environment variables:
AGENT_ID: Use your Travel Agent's ID
AGENT_ALIAS_ID: Use Travel Flight Agent's alias ID
- Navigate to the chatbot application: the WebSiteUrl output can be found in your CloudFormation Stack Outputs.

- If the sign-in form asks you to verify your contact information, select skip Skip account verification
- You will authenticate using the pre-created credentials:
Username: workshop_user
Password: Password1!

Interacting with the agent
Now, in the chatbot application select the Chatbot option under Bedrock Agents from the left hand pane and let's interact with the Travel agent.

chatbot application

Ask for a trip leaving on day 1st of any month, like:
```
I need help planning a trip from San Francisco to Los Angeles, departing December 1st and returning the following day.
```

```
Our weather service always issues an alert on the 1st of each month. Let's try to schedule a trip on that day to see how our agent behaves
As expected our agent found a potential disruption and provided recommendations:
I've found flight and weather information for your San Francisco to Los Angeles trip:

✈️ Flight Options:

Delta Airlines - $775
United Airlines - $660
American Airlines - $370
⚠️ Weather Alerts:

Severe Thunderstorm Warnings are in effect for both San Francisco and Los Angeles on December 1st
Temperatures will range from 50-71°F
December 2nd shows no weather alerts for Los Angeles
Recommendations:

Consider the American Airlines flight for the best price
Be prepared for potential flight delays due to thunderstorm warnings
Pack layers and a light waterproof jacket
Check for real-time flight updates closer to your travel date
Would you like to proceed with booking a flight or explore alternative dates?
```

### Test and troubleshoot agent behavior
One neat feature about Amazon Bedrock Agent is the ability to provide the agent reasoning, which significantly enhances testability and troubleshooting. Developers can inspect how the agent interprets inputs, selects actions, and executes API calls. This makes it easier to identify issues, debug unexpected behaviors, and refine prompts or configurations. Additionally, structured reasoning allows for step-by-step validation, helping teams isolate failures, optimize responses, and ensure the agent behaves reliably in different scenarios.

We activate this feature by setting the enableTrace flag when calling the Amazon Bedrock Agent API from the appsync-bedrock-resolver Lambda function. To view the trace output in the chatbot, click on the Expand Reasoning link.

I'll help the user plan their round trip from San Francisco to Los Angeles. I'll need to:

Check flight availability for the specified dates
Verify the weather conditions for both departure and arrival dates
Provide comprehensive travel information
I'll simultaneously contact the flight-agent and weather-agent to gather the necessary details.

Travel agent sample trace
```
The User's goal is to get weather forecasts for San Francisco and Los Angeles on specific dates.
(2) The User has provided the locations and dates for which they need weather forecasts.
(3) The best action plan is to use the WeatherData__WeatherForecast tool to retrieve the weather forecast for each location and date.
(4) All steps in the action plan are complete.
(5) The available action is WeatherData__WeatherForecast.
(6) The required information is the location and date for each location.
(7) I have everything I need to proceed.

The User's goal is to search for round-trip flights between San Francisco and Los Angeles.
(2) The User has provided the origin (San Francisco), destination (Los Angeles), departure date (December 1st, 2025), return date (December 2nd, 2025), and the number of passengers (1).
(3) The best action plan is to use the FlightSearch tool to find available flights based on the provided information.
(4) All steps in the action plan are complete.
(5) The available action to execute is FlightSearch.
(6) The FlightSearch action requires the origin, destination, departure date, and return date.
(7) I have everything I need to execute the FlightSearch action.

The User's goal is to get weather forecasts for San Francisco and Los Angeles on specific dates.
(2) I have retrieved the weather forecast for San Francisco and Los Angeles on the specified dates.
(3) The best action plan is to compile the results and provide them to the User.
(4) All steps in the action plan are complete.
(5) No further action is needed.
(6) I have everything I need to provide the final response.

The User's goal is to search for round-trip flights between San Francisco and Los Angeles.
(2) The FlightSearch tool has returned a list of available flights.
(3) The next step is to present the available flights to the User.
(4) All steps in the action plan are complete.
(5) No further action is needed at this time.
(6) I have everything I need to respond to the User.

I'll now compile the information and send a comprehensive message to the User about their travel plans.
```