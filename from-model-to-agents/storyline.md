# From text to action storyline

## Slide 1: introduction - from text to action
- an LLM only produces tokens (text) and by itself cannot do anything on your computer
- it needs an application that translates its calls for actions into actual command calls on your computer
- The application that does this is called: harness
- We ask an agent: what date and time it is: it calls bash with `date "+DATE: %Y-%m-%d%nTIME: %H:%M:%S"`  and shows you the result

## Slide 2: the agentic loop - what we call "the agent"
- It is a concept and brought into implementation
- LLMs needs special training blocks to be agent-capable or _agentic_: it needs to learn how to ask for tool calls and more importantly: how to emit these questions in a structured way
- The harness then reads the structured tool call request from the agentic LLM and performs the tool action on the host system
- In a loop with boundaries, but highly autonomous
- Every LLM vendor has its own "standard", so application developers need to implement the vendors schema
- a model becomes agentic when a harness lets it loop on its own output and act through tools without asking
  between steps

## Slide 3: the setup - your first prompt
- It all starts with a prompt from a user of application
- Under the hood - what a harness adds, but you don't see: system prompt, tool definitions, available skills, MCP
- This enters the first turn of the agentic loop and submitted to the LLM
- Let's show a raw JSON here as well, to demystify the agentic magic

## Slide 4: Turn 1 in the agentic loop - the LLM sends its first action demand
- In the live example we have seen that Mark's agent was querying for pre-prints in bioRxiv for the category ``immunology``
- We take this simple example and assume the loop would start here: _Show me yesterday's published pre-prints for the category immunology on bioRxiv_
- We send some system prompt and the tool definitions for bioRxiv's MCP server with the verb ``search_preprints`` and ``get_preprint``
- The LLM decides based on the available tool descriptions and the context, that the MCP server shall be used to fetch pre-prints given some filters (category, publication date)
- The harness sees the request, executes it, waits for the result, and sends it back to the LLM

## Slide 5: Turn 2 and 3 in the agentic loop - the LLM wants to do more
- The LLM decides to fetch some more information for the found preprints (authors, references, abstract) and asks to write a bash script to call the MCP server's ``get_preprint`` function for every listed pre-print
- The harness writes the bash script and sends the path to the LLM
- the LLM decides to call for an execution of the script
- the harness executes the script and submits the output back to the LLM

## Slide 6: The final turn - the LLM decides to stop or a threshold has been reached
- At some point the LLM decides to finish
- A final summary text is shown to the user
- Artifacts like a Markdown file and the bash script might have been created as well

## Slide 7: The magic of reasoning ("thinking")
- It is an additional training of LLMs, so LLMs have been trained to reason
- How is it done: Reasoning happen with RL during training on checkable tasks. The level is a trained configuration and the higher thinking levels correlate with more token usage

## Slide 8: Tools, Skills, MCP
- It is all available "tools" via metadata and is submitted with your first prompt
- It consumes the context (and tokens), so be careful to not flood your LLM
- The more, the better: not. Better to use skills and MCP only when you need it for a project

## Slide 9 What runs where - The boundaries
- Some overview landscape figure and provenance, with worst case scenario, where the MCP server is a third party as is the LLM provider, both even might be outside of Europe
| Where | What runs there | Whose permissions |
|---|---|---|
| The provider | the model and its reasoning | the account holder's, under the provider's terms |
| Local, your login | the harness: loop, approvals, file and shell tools | yours, inherited from the app that started it |
| Local, child processes | bash, python, MCP servers started as subprocesses | yours again, inherited from the harness |
| Remote | MCP servers and APIs reached over the network | the credential you handed them |


## Slide 10 Security: what an agent can do and see
- What a user can do, an agent can do. The harness runs as your user. So what the user can do, assume it to get read, written, executed, regressed, deleted, manipulated by an agent
- macOS credentials: sharing a credential vault with an agent teaches bad behavior
- exposing an agent to your ssh-agent is a terrible idea

## Slide 11 Security: put it in a box
- Levels of containment: dedicated VM, container, sandbox
- Trust the harness: not!
- Strands Box: a new kid for macOS and Linux kernel-hardened sandboxing of agents
- Policies for confinement are still in need of development, and rolling them out for every harness and environment is hard and likely not realistic
- So a dedicated VM remains the primary choice until selectively, under centralized policy and configuration release, we might try local deployment 

