The interaction between a **user** and a dialog flow **agent** consist of the following key components:
_**1. The Invocation**_
The invocation of the agent triggered by a user request

_**2. Intent**_
A mapping between what a user says and the correct action to take. 
_**3. Training Phrase**_

Added to the intent to assist the agent in recognizing the question posed by the user 

_**4. Entity**_
A domain-related keyword which assists the agent in fulfilling the request

_**5. The Fulfillment Request**_
A request sent by an agent to an upstream web service to obtain domain information used the response.

_**6. The Response**_
the response sent to the user 

_**7. Context**_
The state used to **route requests between intents** and **repair broken conversations**.

## Intents
Intent interfaces have the following sections:
### Training Phrases: 
* Modeled as "user says" expressions
* Each expression can be expressed using one of two modes
  * Example mode (")
    * written in natural language and annotated so that parameter values can be extracted.
  * Template mode (@)
    * contain direct references to entities instead of annotations. entity names are prefixed with the @ sign
  (Note: google recommends using examples rather than templates since 1. the machine learning model will learn 
   faster and B. it is easier)

#### Example Annotations




