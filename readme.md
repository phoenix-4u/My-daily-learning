# Day 278 - 21/12/2026

# Day 277 - 20/12/2026

# Day 276 - 19/12/2026

# Day 275 - 18/12/2026

# Day 274 - 17/12/2026

# Day 273 - 16/12/2026

# Day 272 - 15/12/2026

# Day 271 - 14/12/2026

# Day 270 - 13/12/2026

# Day 269 - 12/12/2026

# Day 268 - 11/12/2026

# Day 267 - 10/12/2026

# Day 266 - 09/12/2026

# Day 265 - 08/12/2026

# Day 264 - 07/12/2026

# Day 263 - 06/12/2026

# Day 262 - 05/12/2026

# Day 261 - 04/12/2026

# Day 260 - 03/12/2026

# Day 259 - 02/12/2026

# Day 258 - 01/12/2026

# Day 257 - 30/11/2026

# Day 256 - 29/11/2026

# Day 255 - 28/11/2026

# Day 254 - 27/11/2026

# Day 253 - 26/11/2026

# Day 252 - 25/11/2026

# Day 251 - 24/11/2026

# Day 250 - 23/11/2026

# Day 249 - 22/11/2026

# Day 248 - 21/11/2026

# Day 247 - 20/11/2026

# Day 246 - 19/11/2026

# Day 245 - 18/11/2026

# Day 244 - 17/11/2026

# Day 243 - 16/11/2026

# Day 242 - 15/11/2026

# Day 241 - 14/11/2026

# Day 240 - 13/11/2026

# Day 239 - 12/11/2026

# Day 238 - 11/11/2026

# Day 237 - 10/11/2026

# Day 236 - 09/11/2026

# Day 235 - 08/11/2026

# Day 234 - 07/11/2026

# Day 233 - 06/11/2026

# Day 232 - 05/11/2026

# Day 231 - 04/11/2026

# Day 230 - 03/11/2026

# Day 229 - 02/11/2026

# Day 228 - 01/11/2026
## Choosing the Right Architecture
- Architecture should be designed in order of complexity. agents should be the last choice if workflow is not able to satisfy the need.
- When to use agents
  1. The goal is open ended and cannot be pre-specified
  2. Tool sequences are unpredictable at design time
  3. Tasks require dynamic planning
- Workflows give reliability whereas agents give adaptibility
- Tradeoffs - cost vs capability, auditability vs flkexibility and above.
- Complexity should be introduced only when a simple workflow does not meet its goal and only to the part that needs it.
- A hybrid approach includes an orchestrator that rotes specifc topics to specialist agents which can generate open ended goals

# Day 227 - 31/10/2026
## When Workflows Outperform Agents
- Workflows work at compile time, whereas agents are designed at runtime
- <img width="1888" height="985" alt="image" src="https://github.com/user-attachments/assets/9d2794b2-c887-45f0-bbe0-d69dea90b5c4" />
- 3 things decide if a workflow trumps agents - if the input is structured, if the output needs to be structured, and if every step is known before runtime
- Agent pitfalls - costs tokens for every run and each output step is never auditable. Agents should not be used unless it's necessary.

# Day 226 - 30/10/2026
## Loop Control — Stopping, Iterating, and Escalating
- <img width="1865" height="980" alt="image" src="https://github.com/user-attachments/assets/71db7da4-d049-43b1-bb7e-f62ced102da3" />
- Loop Controls
  1. Termination condition tells the agents when it is done
  2. Turn budget is an explicit number set by developers to restrict maximum loop iterations
  3. Escalation is handing off to a human when the agent is not able to proceed further.
- There are 4 termination scenarios
  1. Task complete - model provides end_turn
  2. Error Threshold - too many consecutive failures
  3. Budget exhausted - token or turn limit reached
  4. Stop Signal - The orchestrator or the agent explicitly asks the agent to halt the proceedings
- <img width="1883" height="966" alt="image" src="https://github.com/user-attachments/assets/f67bba17-60b9-4c25-8334-1d8502bfd7e0" />
- Turn budgets are always safety backstops which are tracked by the orchestrator or the controlling program
- Making progress vs spinning - it's the phenomenon of proceeding towards the goal vs being stuck in the same loop that repeats the same patterns.
- Spinning can be identified by comparing the last n observations for similarity. If the observations are similar, then the loop is likely stuck.
- Iteration vs escalation - the model should keep iterating if it can still make progress; otherwise, it should escalate to a human. Either way, these instructions should be explicit.
- All these help to limit cost for runaway agents and also help not commit unrecoverable mistakes, thus bolstering reliability.

# Day 225 - 29/10/2026
## Perception, Reasoning, Action, and Observation
- Perception - Taking a look at the context window to see what's available.
- Reasoning - The model dynamically adapts to what it saw in the context window to take the next best option.
- Action - Based on the reasoning done by the model, call a tool to take the necessary action
- Observation -  Return the output from the tool use and append it to the context window as an observation.
- <img width="1868" height="1016" alt="image" src="https://github.com/user-attachments/assets/a32a8d87-dfad-4281-8f63-42d60b9c3615" />

# Day 224 - 28/10/2026
## Tool Use as the Foundation of Agency
- Tool use has 3 stages: tool definition that is passed at inference time, tool call that the model makes based on the tool definition, and observation that comes back from the tool call
- When the model decides to use a tool call, the stop reason is tool_use.
- The client-side tool call is executed on the host computer, whereas server-side tool calls (such as web search) are taken care of by the model.
- In a workflow, the developer defines what tools will be used. In an agentic system, the model decides which tool to call at inference time
- Claude selects tools based on the tool definition. An under-defined definition means unreliable tool selection.
- Tools can be of 3 types: Data access (read), Computation (mostly read, like running code/calculators), and external APIs (both read and write)
- After the tool call execution, the observation is sent back to the model using a technique called tool call injection.
- Based on the result, the model decides whether to stop or carry on with the next iteration.

# Day 223 - 27/10/2026
##  Agents, Workflows, and Chatbots — What's Actually Different
- An agentic system is where an LLM autonomously pursues a goal until a stop condition is met.
- A deterministic workflow is where a developer authors a sequence of steps that executes predictably.
- An autonomous agent plans its own steps without agent intervention
- If the workflow is non-deterministic, then it's agentic; otherwise, it's not.
- An augmented LLM contains a base language model, some sort of vector store for retrieval and memory as harness
- <img width="1919" height="1075" alt="image" src="https://github.com/user-attachments/assets/70ea39d1-c21f-4036-a5fa-aeec0ba6da21" />

# Day 222 - 26/10/2026
## Chris Shenefiel Interview
- For GDPR, the data used to train the algorithm and model has to be unbiased.
- A mixed team (govt, legal, internal, compliance, etc.) is necessary to ensure that all aspects are taken care of while designing data security.
- For future AI-based systems, defining proper policies and monitoring them in production will be key for a truly responsible AI system.
- Sometimes, because of bias embedded in data, the AI systems can also become Biased. But the question we have to ask is: is the result by AI a little better than what a human could have done?

# Day 221 - 25/10/2026
## Examples of Fairness
- Building a fair AI system is a socio-technical challenge that needs to be mitigated by involving every stakeholder.
- AI-based systems can be as biased as humans primarily because the underlying data that they are trained on is also biased. Hence, it is important to train systems with a wide variety of data and perspectives that include representation from all developers.
- Incoding is an example of how to make AI inclusive. The goal is to represent all sectors in coding, since code is widely shared and any bias in it can spread quickly.
- Some decisions, especially those that impact life, like hiring, loan approval, etc., should be left to humans, as humans are inherently distrustful of AI for those decisions
  
# Day 220 - 24/10/2026
## Fairness part#2
- The AI-based computer vision systems should be unbiased in terms of detecting disabilities.
- The speech-to-text and text-to-speech applications also should not be biased based on disabilities or first language.
- The GenAI-based evaluation system should be unbiased when evaluating job applications based on abilities.
- The system's response also should not be biased so that it only provides the best answer
- Discrimination in Captha visuals/text should be avoided with multiple validations.
- Humans prefer human evaluation for life-changing decisions like hiring and evaluation

# Day 219 - 23/10/2026
## Fairness part#1
- The COMPAS system was initially developed for generating recommendations for parole officers, but since then has been used in the judicial system, which racially biases one group
- The Algorithm of Oppression exposed Google's autocomplete flaw that is racially biased based on users' data
- Facebook's angry emoji, which equaled 5 likes, was used for recommendation, which was prioritizing hateful content
- The B and G found that the 3 systems of Microsoft, Face++ and IBM performed better on white European males than Black African females.
- They concluded that the benchmark data systems should be unbiased.

# Day 218 - 22/10/2026
## Structured Dialogues - Part#3
- Structured dialogue is a way to break down a problem for an LLM in a request, thought, and answer cycle for an LLM
- Reflexion is a loop in the ReACT framework that evaluates the response produced by the LLM.
- <img width="1350" height="488" alt="image" src="https://github.com/user-attachments/assets/2db0ff2e-bcfc-40ae-b29e-b85f69019f85" />
- The same model or a different model can perform reflexion.
- It requires an evaluation function, but this is not strictly reinforcement learning
- For coding problems, Reflexion can be implemented by asking the LLM to create unit test cases and then executing them to evaluate the code performance

# Day 217 - 21/10/2026
## Structured Dialogues - Part#2
- Chain-of-thought reasoning can be used to think through the problems step-by-step and then provide the answer
- CoT works because there is more computation, and they get specific guidance to answer it
- Order in CoT matters. The idea is to think first and then answer; otherwise, it becomes a Chain-of-BS
- Self-Consistency is a way for LLMs to use COT multiple times using non-greedy decoding with a slightly higher temperature, and then discarding the reason and taking the majority answer.
- Tree of thought is a way to optimize the self-consistency approach by only expanding the CoT branch that sounds promising. This does need a separate state evaluator as the scoring function
- <img width="1356" height="650" alt="image" src="https://github.com/user-attachments/assets/5d0f20a9-036a-48ea-a258-673068db7337" />
- ReACT COT is a way to integrate tool use within an action-and-observation framework.

# Day 216 - 20/10/2026
## Structured Dialogues - Part#1
- Transformers store information in their weights, special tokens, and in their context
- Transformers that have been massively overfitted on the training data store information in their weights in just 2 bits per parameter
- Language and vision models store information on special tokens (such as BOS tokens) and the background of images, respectively.
- System prompts, RAG, and tool use are the ways that transformers use context to store information
- The first thing to try is always in-context learning by giving multi-shot examples
- Since during pretraining, LLMs have seen a lot of structured data, and during fine-tuning they're trained on Q&A, which are structured responses

# Day 215 - 19/10/2026
## Retrieval-Augmented Generation

# Day 214 - 18/10/2026
## Long Context

# Day 213 - 17/10/2026
## Constrained Decoding

# Day 212 - 16/10/2026
## Structured Output
- Tool calls are one way to produce structured outputs
- The LLMs can themselves be prompted to produce the answer in JSON or any other structured format
- Tool calls are a better approach if there is a chance of a parse error.
- The lecture seems to be before the advent of the structured_output parameter that the LLM takes nowadays
- We can use a parser and then retry multiple times. But this may still not succeed. Constrained decoding is the answer for that

# Day 211 - 15/10/2026
## Tool Use - Part #2
- The way to create input data is either to hand-design this data or use Toolformer to generate this data programmatically.
- <img width="784" height="383" alt="image" src="https://github.com/user-attachments/assets/ba28f50e-1df8-4c16-9874-e5dc00c3aa5b" />
- The problem with early tool-call-based models was that it was not possible to add new tools after training
- The way to get around this is to provide many more tools during training and provide a structured JSON-formatted description of the available tools. Because of the way the LLMs were trained, they can generalize these tool calls
- AnyTool is an early version of MCP where the tool definitions themselves are not provided in-context but are dynamically retrieved using only some metadata

# Day 210 - 14/10/2026
## Tool Use - Part #1
- If an LLM has no way to get the answer correct (like the current time) or solve a math problem, then we can write Python code to provide the answer
- The model-generated code should not be used directly, as the code can include hallucinations and might not be very secure.
- A better alternative is to provide the LLM with tools that we have defined, and then the LLM can execute them to get the results
- The tool calls are integrated into next-word predictions, and the tool and the output of the tool call are fed back into the LLM
- <img width="789" height="464" alt="image" src="https://github.com/user-attachments/assets/82fc833e-7f5d-4d26-a12a-d0a519476e8d" />
- Training of tool calls is done using the input sequence as the output sequence shifted by 1, but without the result of the tool calls, as this will be checked in real time
- <img width="782" height="433" alt="image" src="https://github.com/user-attachments/assets/c06693c5-58d6-47d1-bb9e-8c292813156c" />

# Day 209 - 13/10/2026
## Open-Source Infrastructure for LLMs
- Generally, LLMs have 3 types: open models, closed models, and open-source models
- <img width="1744" height="835" alt="image" src="https://github.com/user-attachments/assets/9d2e5c51-11b6-4b5c-aead-ccd2f9b6961e" />
- Open models and open-source models are generally hosted on Hugging Face
- While open model online chats are good for quick testing, security, rate limits, and model limitations are some of the challenges
- Local chat using Ollama overcomes most of these challenges but can serve only single requests
- Large-scale inference servers such as HuggingFace TGI, VLLM, and FastChat can support large-scale generation; they are, however, limited by the number of GPUs available.
- VLLM is the most popular framework with the fastest inference and minimal latency, along with built-in privacy.
- As a training framework, Transformers with TGI and accelerate is the most popular, followed by TorchTune

# Day 208 - 12/10/2026
## Examples of AI Ethics Guidelines
- Ethically aligned design by IEEE is an initiative to bring all practicing professionals on the same page on AI
- The EU has played an important role in shaping AI rules from a governmental perspective
- Health systems need specific guidelines for AI needs special attention
- A good system at UT is a human-AI partnership that benefits society. This society asks questions about AI and its implications for society.

# Day 207 - 11/10/2026
## AI Ethics Guidelines
- AI ethics guidelines had a huge disparity between the Global North and the Global South
- There are 11 core values in AI ethics guidelines
- <img width="616" height="862" alt="image" src="https://github.com/user-attachments/assets/6f6f20bb-1fe1-4f59-b10b-3238f2be0233" />
- The ethics of AI finds that most guidelines are framed in terms of  ethics of justice and ethics of care
- Ethics vs. money is also studied under this guideline
-  They also talk about global perspective and codes.
-  They observed that most of the guidelines stressed Kantian ethics, but stressed that more emphasis should be given to virtue ethics
- The  AI Bill of Rights was released by the White House and stresses safety, data privacy, AI usage notice, human alternatives, and algorithmic discrimination resistance.

# Day 206 - 10/10/2026
## Examples of Codes of Ethics
- The ACM Code of Ethics is a living document. The community enforces and modifies the code.
- The Kansas City Hyatt Regency collapse can be attributed to oversight and no reviews.
- The Engineering Code of Ethics has 8 rules, which try to avoid such incidents.
- For data science, it's important to understand what questions we are answering and to understand that the decisions have real impact on others' lives
- Safety is important, but censorship also needs to be looked at with a nuanced view

# Day 205 - 09/10/2026
## Codes of Ethics part 2
- Ethical principles for ALA include providing the highest level of service, appropriate and usefully organized resources, equitable access & service policy, and accurate, unbiased, and courteous respect for all
- They also uphold intellectual freedom  and resist censorship, protect users' right to privacy and confidentiality, respect IP, and treat co-workers with respect
- They do not prioritize private interest over library stakeholders; they distinguish between personal convictions and professional duties, strive for excellence through professional development, and uphold human dignity and rights
- Core values: access, confidentiality, democracy, diversity, education and lifelong learning, and intellectual freedom
- They also include the public good, preservation, professionalism, service orientation to users, social responsibility, and sustainability
- ALA can update the ACM code of ethics to shape human-centered computing

# Day 204 - 08/10/2026
## Codes of Ethics part 1
- Every profession has a code of ethics that guides which jobs can be done and what cannot be done. This also provides a set of standards for that profession
- In the ACM Code of Computing, contribution to society holds key importance, as all people are stakeholders in computing.
- Avoiding harm, being fair, respecting intellectual property, and respecting privacy & honoring confidentiality.
- We should strive for high quality and hold high standards.
- We should know and respect existing rules, hold professional reviews with proper feedback.
- We should also assess the impacts while evaluating the system thoroughly. Facebook found that the angry emoji is worth 5 like emojis, so they started recommending posts that make people angry. But that's not the right thing to do
- Perform work only in areas of competence
- Foster public awareness by accessing only when needed and with robust and usable security
- Leadership principles include centering around public good, meeting social responsibility, and treating workers humanely; these should be reflected in the code that we follow, professional development should never be stopped, using care when modifying systems, and taking care of infrastructure.
- For any issue, the CARE approach should be followed, which stands for Consider the problem, analyze it thoroughly, review it holistically, and evaluate the effects and impacts of that system

# Day 203 - 07/10/2026
## Speculative Decoding
- Speculative decoding is the process of predicting a set of the next few tokens based on a repeatable common pattern, and then verifying if the prediction was correct.
- A smaller, inexpensive model is used to predict this sequence for the big model. If the big model accepts the probability, then it's used; otherwise, their ratio is used to determine.
-<img width="1377" height="756" alt="image" src="https://github.com/user-attachments/assets/cf70f479-ff2c-48e3-a7bc-dda4449afe53" />
- Medusa is based on tree attention and can speed up decoding by 2-3 times
- <img width="1407" height="787" alt="image" src="https://github.com/user-attachments/assets/32673b09-9560-47bb-93f3-baed44994479" />
- There is not much use of speculative decoding against KV caching, as both reduce the value to O(KN)
- <img width="1360" height="726" alt="image" src="https://github.com/user-attachments/assets/95f61522-a35c-4952-a640-e9d1f1065fd8" />
-

# Day 202 - 06/10/2026
## Page Attention
- Inference of a vanilla attention model runs in O(N^3), as for each of the N tokens, attention of keys, queries, and values has to be computed in O (N^2) time
- <img width="1081" height="564" alt="image" src="https://github.com/user-attachments/assets/1ba4d5cf-ffe8-408f-9344-7a381f3f64d9" />
- Since the keys and values that came before do not change, these can be cached without recomputing every single time, reducing the runtime to O(N^2L)
- <img width="1369" height="770" alt="image" src="https://github.com/user-attachments/assets/c35f99d2-3049-4e25-b324-cc3c6ceb4f23" />
- To reduce the issue of memory in KV caching, grouped and multi-query attention mechanisms are used. This reduces storage by reducing the number of parameters stored.
- <img width="1421" height="669" alt="image" src="https://github.com/user-attachments/assets/1d4e569d-1b3d-4c94-8876-8656d17e2530" />
- Pruning can also be used to remove certain key values for long sequences, but this risks context loss

# Day 201 - 05/10/2026
## Examples of Human Values and Value-Sensitive Design
- Values hold different meanings for everyone. While a community respects the dead by wearing black, another community does the same by wearing white
- For the design of an AI-based system, it is important to consider the 57 values defined by Schwartz.
- In value-sensitive design, Freedman argues that we should be proactive rather than reactive, so we should think outside the box (say, with envisioning cards) before inculcating them in technology and then using them.
- AI should not only be designed for human needs, but it should also consider human values while designing. For example, a flight booking app that not only sorts flights based on price but also sorts them based on human agony is more likely to be accepted by human beings.

# Day 200 - 04/10/2026
## Human Values and Value-Sensitive Design part 2
- Value-sensitive design not only discusses human values but also how those values can be implemented to make technology such as AI better
- While AI needs to be sensitive to human values, it has to be cognizant of the societal impact of those values as a whole.
- Tripartite method of designing human values. This is a cycle
  1. Conceptual - This is asking what and why questions related to a value
  2. Empirical - This involves setting KPIs around the values
  3. Technical - Implementing the values in technical fields. For example, Batya Friedman introduced the concept of private cookies in browsers to protect privacy
- <img width="1099" height="768" alt="image" src="https://github.com/user-attachments/assets/0bc1a80a-e6ab-48e7-bcec-66f000fa9335" />
- They advocate the human values below, which are often implicated in system design
-  <img width="1300" height="700" alt="image" src="https://github.com/user-attachments/assets/a65718c9-75c9-413a-aa90-6038f2dc1a01" />
- Value inventory used
- <img width="765" height="715" alt="image" src="https://github.com/user-attachments/assets/b3fed02b-f635-4d99-b567-7a9f4b674344" />
- And the study finds that in this inventory, the 16 most frequently occurring values are defined as below
- <img width="755" height="718" alt="image" src="https://github.com/user-attachments/assets/5fd848d1-6356-460d-9c77-49f39563259b" />

# Day 199 - 03/10/2026
## Human Values and Value-Sensitive Design part 1
- Different human values motivate different people.
- AI has to be sensitive to human values.
- Schwartz defines human values as
  1. Transsituational goals - While the circumstances change, the goal itself transcends the situation. E.g., a person might switch from paper to electronic health records, but the goal of privacy remains constant
  2. Varying in importance - All goals do not have similar importance. It is important to rate them instead of ranking
  3. Serves as a guiding principle - These get inculcated for life. Can be applicable for a person or a group
- Schwartz's motivational Continuum of values defines how values   
- <img width="1108" height="840" alt="image" src="https://github.com/user-attachments/assets/868d767f-9010-4ef7-8a52-344eab088c3b" />
- Values and behaviour can influence the planning towards it, and depending on them, values can be prioritized for attention. Values also need affirmation in terms of seeing if another person values the same value, followed by the person

# Day 198 - 02/10/2026
## Sequence Parallelism
- Sequence parallelism is the ultimate method to reduce training time for a model
- Data parallelism just takes multiple sequences and puts them on different GPUs. It does nothing for a single long sequence
- Pipeline parallelism splits the layers but does nothing for long sequences
- Sequence parallelism is the way to break the sequence into multiple sequences and put them on different GPUs.
- MLP is easy as they process tokens independently, and each MLP is responsible for generating its own part of tokens without attention
- LayerNorm requires statistics across all weights, but now they are being replaced by RMSNorm, which does not need all weights across GPUS.
- Attention is difficult as keys and values on one GPU have to be attended by a query, which can be on another GPU.
- Ring attention is a way to send the keys across all GPUs and then compute attention and simultaneously send values across the ring.
- <img width="1384" height="678" alt="image" src="https://github.com/user-attachments/assets/d09e6f6a-9fc4-4b4c-988e-3e13d10fbd9f" />
- The idle time problem of ring attention is solved by distFlash attention, where it first eliminates sending keys before values by just sending the queries and getting the result back. That way, all GPUs are always busy
- <img width="1404" height="665" alt="image" src="https://github.com/user-attachments/assets/b9f2bc54-78e5-46ee-88f3-cedd28fb9816" />
- While the memory usage goes down because of sequence parallelism, the runtime goes up to GPU^2
- <img width="1369" height="764" alt="image" src="https://github.com/user-attachments/assets/28392114-0072-486e-93c4-40367ea5bf16" />

# Day 197 - 01/10/2026
## Efficient LLM Training and Inference
- During the training process, we run forward and backward passes, and then we take one step of the optimizer to calculate the loss.
- At inference time, we have to run N forward passes, as we now have n tokens, and each token has to be appended to the previously generated token
- During training, memory usage is O(NL), whereas during runtime it is O(N^2L), as each token now has to attend to all its previous tokens
- During training, activation checkpointing can reduce memory usage by the square root of the number of layers, while runtime (CPU usage) increases by 2
- <img width="724" height="461" alt="image" src="https://github.com/user-attachments/assets/39832556-339e-47e1-ae17-33228feb5fdc" />
- But if N is very large, memory overflows because of the number of tokens, regardless of the number of layers. At that time, we have to use sequence parallelism.
- For inference, the memory is O(N), but runtime is cubed. Speculative decoding can help with it.
- <img width="1223" height="743" alt="image" src="https://github.com/user-attachments/assets/74e58ce2-f68c-4eef-8b8f-20540ed56ce5" />

# Day 196 - 30/09/2026
## Tasks and Datasets
- Text understanding
  1. Reading Comprehension - here the input is a text document along with the question, and the output is the answer. Here, it does not require any external knowledge. It's difficult to evaluate because, even if the answer is unique, a little more info can make it tricky. Benchmark -DRPO
  2. Common Sense reasoning - The input is Question/prompt and the output is the answer. So this requires external knowledge from the LLM's internal training knowledge. It is evaluated over 2 answers, and the LLM has to answer which one is true. The downside is that it does not generate. Benchmark - PIQA
  3. World knowledge - The input is Question/prompt and the output is the answer. The difference is that the previous one was common sense, and this one is about elementary knowledge. Benchmark MLLU
  4. Symbolic problem solving - Question and answer, but solves a problem mathematically or with reasoning. This also does not require any external knowledge. Benchmark GSM8K
  5. Language Understanding - Same as #4, but the reasoning is through the English language rather than mathematical reasoning. Benchmark - WinoGrande
- There are other benchmarks like BigBench, AGIEval, Mosaic Eval Gauntlets
- The other way is to evaluate Language models by pitting them against each other on Chatbot Arena and then evaluating on human evals
- Programming
  1. Human Eval - Read a code snippet or documentation and complete it.
  2. Most Basic Python Programs (MBPP) - Based on assertions, the LLM has to produce the code
  3. Math QA - similar to symbolic problem solving but through programming
- Safety includes counter social biases, toxicity, and Hallucinations
- A fair method of benchmarking does not exist. As benchmarks become public, LLMs are trained on them and overfit, thereby nullifying the benchmarks themselves.

# Day 195 - 29/09/2026
## Examples of Autonomous Cars
- The first car, Boss, that won the DARPA challenge in 2007 was based on GPS signals and had the CPU inside the car
- It used Lasers to detect obstacles and lane markers to keep it on course. It was created in 1 and a half years. They predicted that self-driving cars could hit the roads within a decade, but that proved incorrect.
- Elon Musk repeatedly predicted in 2013 that there would be self-driving cars next year, only to be proven wrong.
- Not only Tesla, Waymo, Honda, and other companies also predicted that they would be ready with their self-driving cars by 2020, but none were able to meet those delivery timelines
- The issue is that real-world AI is really hard to achieve. That is why Tesla is using Human drivers to teach their cars on edge cases.

# Day 194 - 28/09/2026
## Autonomous Cars
- In 1939, the Futurama Exhibit envisioned autonomous vehicles.
- The first DARPA car challenge held in 2003 did not have any winners. The second one in 2007 had a winner.
- For these vehicles, the question is how much is too much
- <img width="1125" height="561" alt="image" src="https://github.com/user-attachments/assets/fa4456b1-b7af-480f-8d10-a4c1132f22e8" />
- The tradeoff between driving 2 mph and causing 0 fatalities but causing deaths as patients cannot reach hospitals on time, vs. highway deaths because of first driving cars are also there. If used judiciously, partial automation can help here significantly

# Day 193 - 27/09/2026
## Examples of Ethics of Care and Ubuntu
- Carol Gilligan argues that women were perceived as emotional, leading them to be treated as irrational. So she introduced the concept of emotional intelligence that eventually became a human quality rather than a feminine quality.
- These qualities are not only morally justified, but are also pragmatic, as by adopting them, companies can ensure wider acceptance within the mass.
- Virginia Held stresses that EoC is different from Kantian, Virtue, and Utilitarian ethics. Relationships between people need to be given greater importance than individual needs.
- The recipient of care's perspective is as important as the provider of care.
- Care ethics started as a feminist theory to counter Gender bias, but it has now transcended to fields like violence.
- How other ethical theories transpire is that they think only in terms of adult human beings, but no human could becomme adults if there was no one to care for them. This applies when designing an AI system.
- Desmond Tutu argues that one does not become human on their own; they become human through other humans by learning from them. A person is a person because of other people
- Ubuntu means to become human; it's also a deep conviction that we become a person through other persons and interdependence. It's about building bridges instead of war.

# Day 192 - 26/09/2026
# Ethics of Care and Ubuntu
- Ethics of care started as a feminist perspective. Carol Gilligan proposed this to counter the patriarchal society existing today
- Ethics of Care starts from care and moves into empathy. EoC stresses this, as without care, humans cannot become human.
- This is followed by relationships, as with relationships, human express their relations. This is followed by privacy.
- Interdependence is another important aspect that EoC stresses, and this is where it is very similar to Ubuntu.
- The cornerstone of Ubuntu is "I am because you are", essentially meaning that a particular human mind does not define what a human being is; it's the perspective of others that defines it.
- Respect for human freedom and rights is a key statement of Ubuntu and stresses communal relationships.
- Some other aspects of Ubuntu are tolerance, consensus, and diversity
- Shared humanity also emphasises connection between humans. So while developing an AI system like HC robots in hospitals, it's important to augment and supplement human care with these systems, not replace it.
- Ubuntu also stresses restorative justice, which teaches us how to live together and move forward from previous injustice while also ensuring that the past injustices are not repeated.
 
# Day 191 - 25/09/2026
## Direct Preference Optimization (DPO)
- DPO is a method to reduce the RL problem to a supervised learning problem.
- It uses a closed-form RL solution objective to create a differentiable function that can be used as a loss for the supervised problem
- <img width="1009" height="727" alt="image" src="https://github.com/user-attachments/assets/ff9fa324-43c0-44e3-8e82-2a164ebc43df" />
- Since it is supervised, it is easy to implement and efficient
- The downside is that it cannot generalize to new data, as steps 2 and3 are always tied together. It can only learn on preference data.
- In industry, both RFHF as well as DPO are used in conjunction

# Day 190 - 24/09/2026
## Watson
- John McCarthy said that AI is related to the task of using computers to understand human intelligence.
- Turing test: Based on the response to a question that both a machine and a human answer, another human has to judge whether the response is machine- or human-generated. If the evaluator cannot tell 50% of the time who's who, then the machine would have passed the Turing test.
- ELIZA was a very simple rule-based chatbot that parroted back the same problem that the user gave and mimicked a therapist in 1966. But even this simple chatbot was able to connect to humans on some level
- IBM created Watson with a huge knowledge database to win Jeopardy
- Since then watson has been increasingly used in healthcare systems to augment the doctor's knowledge for complex cases.
- Watson also committed initial mistakes in Jeopardy, but it was able to win key moments. This built trust in other domains such as healthcare.
- Watson has been trained in oncology by Memorial Sloan Kettering and now extensively helps providers.

# Day 189 - 23/09/2026
## Examples of Distributive Justice and Virtue Ethics
- John Rawls equates justice with fairness and is much more than just efficiency. He bases justice on the institutional rather than the individual level.
- The liberty principle states that every individual should enjoy similar freedom, provided their expression of freedom does not trample others.
- Fair equality of opportunity states that the opportunity for any position should be based on merit.
- Difference principle states that inequalities can be tolerated provided the person with the least privileges benefits the most.
- The veil of ignorance, proposed by Rawls, advocates that we should be ignorant of our biases and circumstances so that we can objectively consider how societies could operate
- Aristotle advocated that, by honing virtual habits, people will make the right choice when faced with an ethical challenge. Example: Batman not killing Joker when he gets a chance is an example of virtue ethics, as Batman does not want to be the person who takes a life.
- Arsitotole suggested that to be a good individual, we should pretend to be good, and eventually we will be good. So fake it till you make it.
- The golden mean is where we take the middle path between two extreme courses of action

# Day 188 - 22/09/2026
## Distributive Justice and Virtue Ethics
- Equality means giving everyone the same chair to watch a match over a fence regardless of their height; equitable means giving the chair to whoever needs it to peek over the fence; and justice implies there should not be a fence at all.
- **The Equality principle** states that each person has an equal claim to a fully adequate scheme of basic rights and liberties. Example: the US bill of rights
- **The fair equality of opportunity** states that citizens who possess similar sets of talents and motivation should have an equal chance to attain  the various offices and privileges in society. Voice's anonymized audition is an example of this.
- **The difference principle** allows for a smaller share of resources for one social position only when the worse-off group does better than they would under any distribution, including an equal distribution. Progressive tax brackets are an example of this.
- Virtue ethics is attributed to Aristotle, who advocated for one to be the best version of themselves
- Aristotle advocated the golden mean, which argued for always taking a middle ground while taking a decision
- <img width="571" height="861" alt="image" src="https://github.com/user-attachments/assets/15936c5f-f5c9-4def-8c87-3f03133a0411" />
- Ben Franklin used to track his virtues by noting them down and marking the days on a calendar when he violated any of them. That made him be a better person 

# Day 187 - 21/09/2026
## Reinforcement learning using human feedback (RLHF)
- RLHF follows a 3-step process: instruction tuning an LLM, using the response of the LLM to be ranked by a human to train a reward model, and then using this reward model to create a policy to fine-tune the original model
- <img width="1165" height="720" alt="image" src="https://github.com/user-attachments/assets/b2199f08-f554-46a5-a1a1-754bff7ee6a3" />
- In step 2, the loss of the reward model is determined by pairwise loss that maximizes the preferred request-response pair over the other ones
- <img width="1368" height="731" alt="image" src="https://github.com/user-attachments/assets/e0231c95-3bbf-4510-bf2d-16c86cc42ddb" />
- In step#3, the model generation is scored by the reward model, and then, based on the reward model's loss, the original model is fine-tuned.
- The initial GPT model uses a proximal policy optimization reinforcement learning strategy
- <img width="1428" height="825" alt="image" src="https://github.com/user-attachments/assets/b488bc89-cc11-492a-867c-93c5e8258fce" />
- A much easier algorithm like Leave-One-Out does a better job of learning than the PPO algorithm
- The RLOO algorithm modifies step#3 to look at all possible completions with respect to any one of them and then judge how that specific response fares compared to the mean of all of them.
- <img width="1368" height="726" alt="image" src="https://github.com/user-attachments/assets/d606596f-6988-49f8-a09c-c12d38413691" />
- RLHF alone degrades the model performance, as training a model intensely on such policies might make the model not answer anything.
- The solution can be to add a KL-divergence penalty between the instruction-tuned and RLHF model or mix in pretraining data/gradient while doing RLHF training to make the model remember its original goals.

# Day 186 - 20/09/2026
## Instruction Tuning
- A model without instruction tuning cannot respond to questions and have dialog, as it will still  focus on next-token generation.
- Instruction training is a way to teach an LLM to have a dialog. It has a specific structure that is used to tune the model with
- <img width="1396" height="723" alt="image" src="https://github.com/user-attachments/assets/f74b0590-37f2-4f97-88c9-8b7e4719ccd5" />
- So it's no longer just training the LLM on an input corpus so that it just produces the next word; it is now giving it a structure so that it produces a coherent output.
- The loss is never on the user message; it is always on the LLM message with the last EOT token prediction.
- The system message is used to fine-tune LLM behaviour globally
- Initially, humans generated these structures, but now LLMs and previous chat interactions are used for these structured trainings.
- The code completion training approach is a bit different: we provide them with a pre- and post-block to show the start and end of the code, and the LLM needs to predict the code in between.
- <img width="1379" height="576" alt="image" src="https://github.com/user-attachments/assets/7afd1114-b601-4b99-bbae-3ff6c200ad35" />
- Instruction-tuning tells models what to do but does not tell what not to do.

# Day 185 - 19/09/2026
## Generation
- To produce the next tokens, the easiest token generation approach is Greedy sampling, which is to sample only the most probable token
- But the downside is that it produces a single sequence and makes bad local decisions
- Beam search keeps K top samples around, but might produce very weird output where it may repeat the same phrase over and over again
- Random sampling generates the next token based on the probability of that token. A downside of this is that there is very minimal probability that we sample something very unlikely.
- A better approach is Top-K sampling, where, based on k, we can sample only the top most probable tokens, so that the generation is always probable
- It is very difficult to fix k.
- Top-p sampling sorts all token probabilities and considers only the top p probabilities for generation. This produces the most interesting texts and is used almost everywhere. Mean p is a similar approach where the probability scales them with alpha 
- <img width="1327" height="668" alt="image" src="https://github.com/user-attachments/assets/368942fe-a98a-481a-8d12-53cd38d2fbc0" />
- Setting temperature to 0 means greedy sampling, as the logits are raised to the power T, so as T approaches infinity, the highest probability is always the one that is chosen. Similarly, as T moves to infinity, all tokens become equally probable and hence have high creativity. 
- [bos] and [eos] are used to begin and end a sequence and are also useful for attention representation to start and end

# Day 184 - 18/09/2026
## LLM Architecture - Decoder-only and Sequence model
- Decoder-only models have a very simple architecture, where they only look at the current tokens and all other tokens before that. They do it using causal attention
- They have multiple special tokens like Start, Delim, and Extract. The extract token comes last so that it can have causal attention across the network
- GPT-1 popularized this concept, and Llama, Mistral, and all large language players followed suit. Mistral later brought in sliding window attention and mixture-of-expert models, which refined the architecture.
- <img width="1397" height="696" alt="image" src="https://github.com/user-attachments/assets/a3800822-d76c-4bc2-a92f-8ad43d24c8c8" />
- The input to the decoder-only architecture is a massive corpus of text (the whole of the internet), and then it performs next-token prediction
- They use teacher forcing, where the next word prediction can be done in parallel.
- Decoder-only models can memorize training data well and preserve the meaning of tokens in up to 2 bits per parameters
- The information can either be stored in their weights or during fine-tuning in their context/prompt template.
- Sequence models are like decoder-only models, but replace the causal attention with a recurrent neural network where the input features build the RNN token by token
- <img width="1355" height="846" alt="image" src="https://github.com/user-attachments/assets/8797ebfe-df30-4ad7-801c-791efa02b718" />
- They have an input, a hidden state, and then finally the output representation
- <img width="1241" height="543" alt="image" src="https://github.com/user-attachments/assets/17dd6da8-f2cd-48c7-b827-33af2351c054" />
- During test time, the inference of a sequence model is very fast as it forces information into the hidden state as it builds it step by step, whereas the transformer has to attend to all previous inputs every time because of causal self-attention.

# Day 183 - 17/09/2026
## LLM Architecture - Encoder - Decoder and Encoder-only
- Encoder-decoder architecture is where the encoder encodes questions or prompts as the input and produces the autoregressive probabilities one by one
- The main difference is encoder self-attention, in which every token can look at every other token, whereas in the decoder it is causal attention, which can only look at all tokens that came before (as the next token has not been generated yet.
- <img width="1044" height="587" alt="image" src="https://github.com/user-attachments/assets/03af5f7e-5d01-4195-ac8a-488b321ea165" />
- The loss is entirely on the decoder (cross-entropy loss on the shifted training set), and there is no direct loss in the encoder
- Encoder-only models are sometimes used mainly to turn an input prompt into an output sequence embedding
- BERT is an encoder-only model that was used for masked token and  next sentence prediction
- <img width="1021" height="511" alt="image" src="https://github.com/user-attachments/assets/507b58b1-d50d-40ee-8410-52aee2c74218" />
- Even though they are encoder-only models, they have a separate lightweight head to convert the embedding into text
- They  are not good at generation and scale worse with data

# Day 182 - 16/09/2026
## LLM Architecture - Tokenization
- 1 character does not always align to 1 symbol. Emojis are encoded in UTF-8 and expressed by 4 characters.
- Ordinal encoding of characters is not a good approach, as `ord(a) + ord(b) != ord(c)`
- Tokenization using one-hot embedding or `torch.nn.Embedding` is better, as it is independent of the characters
- Detokenization is converting back the output tokenized characters. They sometimes produce incorrect UTF-8-encoded characters.
- Splitting character by character will create very long autoregressive sequences. A better approach is to perform byte-pair encoding.
- BPE encodes 2 characters that appear together most frequently at a time. This is repeated with the most frequently occurring pairs over and over again till some Threshold is reached
- BPE also has special tokens
- <img width="435" height="536" alt="image" src="https://github.com/user-attachments/assets/a119791d-150b-44b4-b79f-43530c43d03d" />
- Tokenization may suffer from multiple aspects of not being good at maths; counting letters is difficult, and there is not always a 1:1 mapping.

# Day 181 - 15/09/2026
## Interview with Doug Schuler
- Doug argues that Ethics is the way someone lives their life, doing morally right things
- He is a strong advocate of civic intelligence, which states that an individual ought to contribute to the society that they are living in in the morally right way. If someone is living in isolation, then he also becomes part of the problem. So it's not just enough to be not unethical; it is very important to be ethical.
- Responsibility should not be treated as a burden but as an opportunity in a career, a sense of accomplishment that one made the world better.
- One should look ahead and assess the consequences of their actions and then perform their moral duty.

# Day 180 - 14/09/2026
## Examples of Deep Blue
- It took 12 years for IBM to prepare the software to defeat Deep Blue
- Garry Kasparov argues that while the existing Chess playing softwares were brute-force algorithms that were programmed, AlphaZero, which is based on a neural network architecture, was much better, as it taught itself from scratch just based on the given rules and then played 60 million games to perfect them.
- Though a chessboard rarely makes a good simulation of AI acting in a social environment, it still shows it can understand rules and, consequently, ethical systems to behave better. 

# Day 179 - 13/09/2026
## Deep Blue
- Lucas argued that a human mind can never be modeled by any machine.
- Any machine learning model generally follows and reduces a human mind to a model, and that is the reductionist theory. But the human mind can have infinite model possibility
- Deep Blue lost to Kasparov the first time, but won the 2nd time.
- The way IBM trained the model was 1 at a time.
  
# Day 178 - 12/09/2026
## Examples of Kantian Ethics and Consequentialism
- Kantian Ethics and Deontology specify following the rule and do the duty. The results are not important if one follows the rule
- Strictly following the rules might bring in moral challenges, as deontology might prohibit lying even if to someone's life
- Osmov's law states that
  1. A robot may not harm a human being or should not allow its inaction to cause harm to a human
  2. A robot must obey the instructions of a human unless it violates the first law
  3. A robot must protect itself unless it violates the first and second law
- Consequentialism is opposite to Deontology as it judges an action by its result. The end justifies the means.
- In The Wrath of Khan, Spock prioritizes the needs of the many over his own needs by sacrificing his own life to save the ship, even when it meant disarming and deceiving his way into the nuclear chamber

# Day 177 - 11/09/2026
## Kantian Ethics and Consequentialism
- Kantian Ethics advocates that one should only take any action if the rule following that action can be universally applied
- So if rules are followed, then results are also going to be consistent and will make a stable society
- Kant advocates that there are some perfect duties that one must do and imperfect duties that one should do
- Humans should always be treated as a subject and not an object, as they have agency
- Consequentialism advocates judging an action based on consequences and not just the rules, contrary to Kantian Ethics.
- Moral Calculus is a way to attribute a monetary value to an ethical situation. Such as the value of a human life in case of an accident-related death in the workplace. Such a way of valuation is not at all recommended but is still practiced today.
- If Moral luck, which means final luck for a moral action, leads to bad consequences, consequentialism treats this as bad.
- To address the deficits of both act consequentialism and Kantian Ethics, we dive into rule consequentialism, which specifies that an act is morally permissible if it is permitted by rules selected for their consequences

# Day 176 - 10/09/2026
## Batya Friedman interview
- Ethics is a personal belief system where we can define what we can be and what we should be.
- The material implications of machine learning are huge
  1. The compute, such as GPUs, needs a tremendous amount of power to run and is cooled by water
  2. These need a lot of data, which comes from a lot of sensors that need maintenance, and the data needs to be stored on servers.
  3. These AI systems are then operated on their own servers that need maintenance
- Underrepresented groups need to be part of policymaking so that policies can be diverse. This marries technology to how they impact daily lives
- Ethical philosophies are diverse in nature, so inherently during advancement some ethical perspectives will break down. To that effect, one should be smart to identify what is better instead of arguing over what's right.
- Also, no one can predict how tools and technologies will be used as we go forward. They might be used in unintended ways, and therefore we should always adapt our ways based on future developments.

# Day 175 - 09/09/2026
## Examples of Dartmouth Conference on AI
- John McCarthy, who coined the term AI, was first inspired by an idea where the human brain and a computer's ways of working were equated in a conference.
- John Macrthy believed that they could progress significantly towards replicating human AI during the Dartmouth conference, but later realized that it would be too unrealistic.
- It is important to realize that imagination converts things to reality. Some easy problems in terms of supercomputers have been achieved, whereas some hard problems such as an invisible man or time travel are still not reality. However, progress has been made
- LISP was the first general-purpose programming language for machine learning, whereas ELIZA was the first chatbot
- Some early work in the 90s included AI-guided self-driving cars, language and image pattern analysis
- A pivotal point in AI was when Deep Blue defeated Garry Kasparov
- In modern days, due to increased computing power and availability of large datasets, training really large AI models is possible.
- We have to stop and think about what AI can do versus what AI should do.

# Day 174 - 08/09/2026
## Dartmouth Conference on AI
- The idea of neural nets was originally developed in 1943
- The neural net was inspired by the human nervous system; automata developed in the 15th century used simple mechanical clock motions that could be programmed, and telephone exchanges connected various lines to establish communication.
- This inspired Shannon's Theory of Information in 1948 that designed a system of source -> transmitter -> signal + noise -> receiver -> destination
- The next idea came from the Turing machine, where the concept of automata as a finite machine was established.
- This necessitated the need to have a healthy discussion about AI and the future of AI. This led to the Dartmouth conference in 1956, funded by the Rockefeller Foundation
- This is considered the birthplace of AI, as this is where all important historical figures converged to discuss what AI means.

# Day 173 - 07/09/2026
## Examples of Buddhist Ethics and Islamic Ethics
- Buddha understood the struggle: seeing an old man, anguish; seeing disease and pain; seeing a corpse
- Once you cross the river using a raft (journey across life), once you understand it, there is no point in remaining attached to it.
- Religion is now being preached through AI Robots so that people can feel close to it. The response has been positive
- Within Islam, various sects believe in various sects.
- Islamic ethics specifies a golden rule which specifies that one should behave with others as they expect to be treated by them 

# Day 172 - 06/09/2026
## Islamic Ethics
- Zakat provides the concept of spending wealth on family and relatives, Orphans, the poor, the travelling, the homeless, the needy, and freeing enslaved people
- There are 5 ethical categories of action
  1. Obligatory acts - must do - Ritual prayer, Zakat
  2. Recommended acts - should do - Charity
  3. Permitted acts - may or may not do - Depends on the individual
  4. Discouraged acts - shouldn't do - Reprehensible acts that are not strictly forbidden
  5. Forbidden acts - must not do - Murder, theft, etc.

# Day 171 - 05/09/2026
## Buddhist Ethics 
- Though Buddhism was born in India, it spread its influence throughout Southeast Asia, including China and Mongolia.
- Buddha taught 4 noble truths - Life has inevitable suffering, there is a cause of suffering, there is an end to suffering, and the end to suffering is contained in the Eightfold Path.
- The Eightfold Path contains 8 virtues: Right understanding, thought, speech, action, livelihood, effort, mindfulness, concentration
- These lead straight to virtues and non-virtues:
  1. Mind - Generosity vs Greed, loving-kindness vs Harmful intent, correct vs wrong view of reality (denial of the cause-and-effect relationship)
  2. Speech - Speaking honestly vs lying, reconciliation vs divisive speech, pleasant vs harsh speech, meaningful vs pointless gossip.
  3. Body - protect life vs killing, donation vs stealing, discipline vs sexual misconduct
- AI ethics corresponding to nonviolence vs. wars and its utilization is a moral conundrum

# Day 170 - 04/09/2026
## Will Griffin Interview

# Day 169 - 03/09/2026
## Examples of Babbage’s Engines

# Day 168 - 02/09/2026
## Babbage's Engine

# Day 167 - 01/09/2026
## Examples of Indian Ethics and Classical Chinese Ethics

# Day 166 - 31/08/2026
## Indian Ethics and Classical Chinese Ethics

# Day 165 - 30/08/2026
## Which Gen AI Model to use

# Day 164 - 29/08/2026
## Latent Diffusion and SOTA

# Day 163 - 28/08/2026
## Diffusion Models

# Day 162 - 27/08/2026
## Dall-E

# Day 161 - 26/08/2026
## Vector Quantization

# Day 160 - 25/08/2026
## Autoregressive models
- Autoregressive models are density estimation-based models
- Autoregressive models compute the probability one pixel at a time. They predict the next pixel conditioned on the probabilities of previous pixels
- Training can be done using teacher forcing (see below), so it's fast, but the inference is very slow
- WaveNet, which Google used for speech synthesis, is an early successful implementation of autoregressive models
- Pixel CNN is also an implementation of these models, which can generate pixel by pixel or bit by bit.
- These models are extremely slow and computationally heavy, as we need to look at all dependencies and learn a complex function 
- These also need to make the right decision very early, as later generations will always depend on the previously generated pixel probabilities
- Using arithmetic coding, these models can also compress an image
- <img width="751" height="424" alt="image" src="https://github.com/user-attachments/assets/8a211392-cd2c-4587-a59c-4297384747fa" />

# Day 159 - 24/08/2026
## Flow-based models
- Flow-based models do both density estimation and sampling processes simultaneously, with it primarily being a density estimation model.
- The idea is to make the network invertible such that, for a generative network G: z->x, G inverse exists.
- <img width="1421" height="818" alt="image" src="https://github.com/user-attachments/assets/1a9ffe54-fff6-49fe-b012-95f40546f25c" />
- These invertible networks have a specific structure that makes them invertible. The idea is to map this to a Gaussian distribution N(0,1) so that we learn the s and t network parameters through backward and forward propagation.
- <img width="795" height="461" alt="image" src="https://github.com/user-attachments/assets/5ddaf2f1-ffa5-4dc4-b250-1b8f5c0aad8a" />
- The 2 functions described above are evenly distributed in an alternating pattern so that the learning is efficient.
- Hence, at the cost of the model being very restrictive in its architecture, the flow-based models produce very stable training and good results.

# Day 158 - 23/08/2026
## Generative Adversarial Networks
- GANs are sampling-based models, i.e., given random noise z, they can predict p(x)
- GANs play a 2 player game where generators generate an image from noise z, and the discriminator detects whether the generator generated a real or fake image.
- The training objective of the discriminator is to maximize the loss between real and fake images, whereas the generator's objective is to minimize the loss between its output and the discriminator's loss
- <img width="1372" height="685" alt="image" src="https://github.com/user-attachments/assets/2f50b86d-b1a5-4ca4-b5d3-c80f7bd7173b" />
- This works with the help of Jensen-Shannon Divergence, which tries to minimize the loss between the distribution of images generated by the generator and the distribution of real images
- They are very difficult to optimize, as for every step of G and run an optimizer pass for D. So people pray for convergence.
- GANs have been used for image resolution enhancement where only the discriminator is used to classify a GAN loss.

# Day 157 - 22/08/2026
## Variational Autoencoders
- Autoencoders are a set of encoder-decoder networks, where the encoder encodes a signal into a subspace, and the decoder decodes that subspace into the signal
- <img width="1371" height="656" alt="image" src="https://github.com/user-attachments/assets/7c8a3866-4682-4690-864a-da0545668879" />
- The subspace variable z (bottleneck) learns to represent the image data in a very compact form. But the problem is to come up with different Z values to produce new output signals (images for this example)
- In Variational autoencoders, both the encoder and decoder generate a probability distribution instead of one subspace and one image out of it.
- This works with KL divergence. So the idea is to draw a sample x from a Gaussian distribution with a mean close to zero and a standard deviation close to 1 and then predict z
- <img width="1412" height="731" alt="image" src="https://github.com/user-attachments/assets/3c6721ce-ad87-4b51-bc54-87d86f5c78f8" />
- Because of the squared term in L2 loss, the variational autoencoders suffer from reconstruction loss as it mixes images, resulting in blurry output.
- Also, because the input images cannot overlap, if the decoder network picks up samples from that subspace, they would result in output noise

# Day 156 - 21/08/2026
## Generative Models
- Discriminative models predict Y given some input X. It always needs an input and an output.
- <img width="1326" height="664" alt="image" src="https://github.com/user-attachments/assets/7c82102c-30cd-4651-bc96-b2268b81d886" />
- Generative models try to learn the probability distribution over certain data samples. It does not come with any training set.
- Generative models are very difficult to structure
- There are 2 types of Generative models: sampling and Density estimation
- Sampling needs to generate new data based on Random or structured noise.
- Density estimation is to understand the distribution of data and to predict P(X) in a structured way
- <img width="1334" height="708" alt="image" src="https://github.com/user-attachments/assets/5458688a-c086-4565-98e2-2ed55fbd183a" />
- The current SOTA in Generative models is diffusion models and autoregressive models.

# Day 155 - 20/08/2026
## Open Source infrastructure for model training Part 2
- Fully Sharded Data Parallel is the most memory-efficient way to train the model
- This will distribute the weights of a group of layers to all GPUs for forward and backward passes, and then it will scatter the gradients across all GPUs. Each GPU is responsible for keeping its weights and gradients
- FSDP works very similarly to DDP. So FSDP can be implemented after setting up DDP. This can also be called using torchrun
- <img width="1285" height="701" alt="image" src="https://github.com/user-attachments/assets/8d1435d8-0bd2-409a-b572-edd5bd6dc6c5" />
- FSDP reduces the model weight memory footprint to 1/2 compared to DDP (if there are 2 GPUs)
- DeepSpeed is a framework for training Deep networks. Under the hood, DeepSpeed takes care of multiple things, as shown below
- <img width="1367" height="601" alt="image" src="https://github.com/user-attachments/assets/9c60ed2f-2131-404d-baf5-56e1f4e743e4" />
- DeepSpeed settings can be saved in an optimizer file.
- PyTorch Lightning is an abstraction of multiple training methods and takes care of logging DP, DDP, and FSDP by itself. We import the Lightning module
- <img width="981" height="757" alt="image" src="https://github.com/user-attachments/assets/d1a83179-5140-4cf6-946a-d686d962d2e6" />
- <img width="1202" height="640" alt="image" src="https://github.com/user-attachments/assets/9fddbdeb-c704-456e-9de7-30861b53fc82" />
- Debugging is more complex and gives less flexibility. It also has potential infra overhead, and the API is still changing.

# Day 154 - 19/08/2026
## Open Source infrastructure for model training Part 1
- The easiest way is to use checkpointing. We can just wrap the module type in checkpoint and also provide the input.
- The momentum memory only comes into play when we hit the `optimizer.step()` function
- As we increase the batch size, we run the risk of OOM
- With checkpointer, the memory requirements are much lower, but the backward computation is much slower
- Flash attention is already built-in in the PyTorch implementation, so we do not need to implement it separately
- If there is more than 1 GPU, DataParallel can be used.
- <img width="1200" height="809" alt="image" src="https://github.com/user-attachments/assets/a74931a5-74f6-45b1-9aff-c11fb97feec9" />
- DataParallel is dependent on the batch size
- If there are multiple nodes, we use DistributedDataParallel. This runs using torchrun instead of Python. This ensures that the same Python scripts run in parallel on all nodes and synchronize during forward and backward passes, ensuring gradients and weights are shared. 
- <img width="1401" height="745" alt="image" src="https://github.com/user-attachments/assets/b1349b3b-5ac7-430d-bab6-48c8089f80db" />
- Distributed data parallel per GPU consumes more memory, as it will allocate additional memory to share weights across GPUs

# Day 153 - 18/08/2026
## Flash Attention
- During attention calculations, we need to compute the self-attention operation for each of the tokens in the sequence. Depending on the context window, this can be 8k or more tokens (N), whereas the token embedding dimension (d) can be relatively small.
- So the idea of FlashAttention is never to store these N*N calculations in memory, but to compute them transiently till the final output and then discard these big matrices without storing them in memory
- It does so by calculating each cell of a matrix and then computing the overall softmax, so it only requires O (d) memory.
- <img width="1266" height="612" alt="image" src="https://github.com/user-attachments/assets/063ae29d-7d4b-420a-b03b-0a22c2ed487e" />
- Since the intermediate tokens are discarded, they are recomputed during backpropagation. So only the block whose operation is ongoing is stored in SRAM
- <img width="1271" height="641" alt="image" src="https://github.com/user-attachments/assets/2921dc96-b4a6-4a1d-a8da-aedd95414c17" />
- Flash attention architecture 1 can only achieve 30-40 % utilization of the teraflops available in the GPU
- Flash attention 2 and 3 address this, where it can utilize up to 75% of the teraflop capability by reversing the loops of computation of the attention weights and heavily focusing on matrix multiplication. The downside is that it has to be human-engineered, specific to a GPU.
- Fusing operations such as Matmul + softmax, Matmul + non-linear saves a lot of memory. Chunking strategy (breaking the Key and query matrices into blocks also saves memory
- The alternative to writing a specific FlashAttention implementation is to use `torch.compile()`. This abstracts the low-level GPU-specific coding and helps to keep the focus on implementation. A parallel analogy to these would be compilers for programming languages
- <img width="617" height="725" alt="image" src="https://github.com/user-attachments/assets/65a3f2f7-8c7b-44d9-b3b2-a911f55d1883" />

# Day 152 - 17/08/2026
## Checkpointing
- One way to further save memory is to perform backpropagation without storing activations
- The idea is that we compute a forward pass without storing any activations, and when backward is necessary, we compute forward again for each layer up to that layer
- The downside is that this will require N^2 computation
- <img width="1351" height="710" alt="image" src="https://github.com/user-attachments/assets/0db6c86c-342b-46d1-bf15-d24cd066471a" />
- Activation checkpointing is to store a few activations within a block, compute the gradients with forward and backward passes within the block, and then discard the memory
- <img width="1309" height="687" alt="image" src="https://github.com/user-attachments/assets/940535c2-539c-4fb1-a14a-302e152b4a90" />
- Controlling the randomness is critical in checkpointing, as computing 2 different gradients during 2 forward passes will give garbage gradients
- Checkpointing is done by defining a hook for the module/block that we want to checkpoint
- <img width="1376" height="595" alt="image" src="https://github.com/user-attachments/assets/c3fa57be-25e0-4df9-9fbd-45b13d26646c" />
- If the inputs have varying sizes, then we can offload the batch that does not fit on the GPU to the CPU for processing without crashing the training process due to GPU OOM
- <img width="1369" height="716" alt="image" src="https://github.com/user-attachments/assets/bfb4b2d9-9891-42b8-8a76-0706ecdaeca5" />

# Day 151 - 16/08/2026
## Low-Rank projections
- As we go forward through a neural network, we store all activations for backpropagation calculations
- During backpropagation, the gradients are calculated to update individual layer weights, and the activations are discarded as each layer's gradient is calculated.
- <img width="700" height="1545" alt="image" src="https://github.com/user-attachments/assets/34acaf91-c8f3-48ce-be18-844aabc76991" />
- Peak memory usage is at the end of backpropagation, where all the gradients are stored and used to simultaneously update the weights during `optimizer.step()`.
- A memory-efficient backpropagation can be to call `optimizer.step()` at every layer so that the weights are updated at every layer, and there is no need to store the gradients after they have been calculated
- <img width="1195" height="588" alt="Screenshot 2026-08-30 at 2 03 48 PM" src="https://github.com/user-attachments/assets/ec1918e8-f49d-4c53-b76d-dbaeecfa610f" />
- Galore does 2 things at a time. It reduces the number of stored gradients. It also reduces the memory footprint of the momentum terms stored in the optimizer by performing a singular-value decomposition and then projecting it back up while updating the weights.
- <img width="1201" height="614" alt="Screenshot 2026-08-30 at 2 15 18 PM" src="https://github.com/user-attachments/assets/22102f07-778f-446f-89d1-2b0a5d9bf0f1" />
- Every 200 steps, this SVD needs to be calculated
- Finally, to reduce the weight parameters and optimizer state parameters together, Quantized GaLore or QGaLore is used.
- This approach allows us to train the model from scratch. The drawback is that this is very slow (SVD computation), single-GPU only, and still not stable.
- In the future, A hybrid algorithm that combines QGaLore and QLoRA might be the way forward

# Day 150 - 15/08/2026
## Qlora
- LoRA still requires the entire 4N bytes for the original weights
- QLoRA applies the concept of LoRA on top of a quantized model
- <img width="1370" height="608" alt="image" src="https://github.com/user-attachments/assets/9f62dc9e-b0d0-4c7a-9d45-502153090f25" />
- The weights of QLoRA have to be trained in full 32-bit precision, which is not an issue as the number of trainable parameters is very low
- This has the advantage that any new weight computations are now in floating-point format and are not lossy.
- The overall memory footprint is 1/2N bytes +16M bytes ( M ~1-5%)
- Certain tasks in QLoRA may require a large rank R

# Day 149 - 14/08/2026
## Quantization 
- Quantization in float8 and float4 would not work because they would lose precision, and the precision values can no longer represent adjacent values.
-  A better representation would be in terms of integers, where 1 bit is used for the sign, and the remaining 7 bits (or 3 bits) are used to represent the weights
-  The max and min weights are equally divided across the entire range of the integer scale (-127 to 128 or 0 to 255)
-  The floating-point weights are rounded up or down to get the closest representation
-  Integer Affine Quantization (0 to 255) is better than Integer scale quantization (-127 to 128), as negative and positive numbers can be measured in one scale (in the case of Llama 3.1, -0.83 is represented by 0 and 3.21 is represented by 255)
- Blockwise quantization helps mitigate the outlier weight challenge.
- <img width="1187" height="723" alt="image" src="https://github.com/user-attachments/assets/3e160467-fe2f-486b-b55c-5a63c4238b19" />
- 8-bit Adam can be used to train a model from scratch
- Stochastic rounding can be used to get around the problem of always rounding up or down
- Theoretically, 2 bits are enough for holding information per parameter. Practically, we should not go below 4 bits.

# Day 148 - 13/08/2026
## Low Rank Adapters
- For low-rank adapters, we can initially take a pretrained network and update its input embedding layer and output classifier layer. That is, train a small subset of the entire network with momentum and gradients
- But that does not fully ensure the Network learns something interesting, as the parameters of the layers are frozen
- Low-rank adapters express the entire pretrained weight by creating two separate matrices whose matrix multiplication can represent the shape of the entire weights, but individually have a low dimension in one of their axes
- <img width="764" height="357" alt="image" src="https://github.com/user-attachments/assets/152d397d-2cd9-4a42-9cbf-d65d75cb783b" />
- LoRA for the A matrix should be a small random value, whereas matrix B should be initialized to 0. So during the first forward pass, the random matrix will cancel the random initialization. During backpropagation, B should be adapted to the label and the pretrained weights
- LoRA can be applied to the MLP and Attention Layer
- In practice, there is a scaling parameter alpha, which is multiplied with the LoRA weights, and the weights are divided by the Rank so that the parameters (learning rate/momentum) are independent of the Rank
- <img width="769" height="390" alt="image" src="https://github.com/user-attachments/assets/6368eff8-e4e0-41d3-aa7b-0ee91d59f519" />
- So, in essence, LoRA reduces the 16N memory requirement to 4N + 16 M bytes, where M is 1-5% of N
- <img width="770" height="420" alt="image" src="https://github.com/user-attachments/assets/7a3b5c18-7e3b-47d2-b038-894a1270bbe3" />

# Day 147 - 12/08/2026
## Zero redundancy training
- Here we assume that we have 100 -1000s of GPUs. We will combine data parallelism with model parallelism
- Zero-1 - Optimizer state partitioning - Distribute the momentum parameters (1st and 2nd) across all the GPUs, while keeping the weights and gradients on each GPU
- This reduces the overall memory requirements by 3 to 4 times
- <img width="1377" height="744" alt="image" src="https://github.com/user-attachments/assets/4ee0248c-b72c-4ab4-b166-318bc4725c2d" />
- Zero-2 - Here, the gradients are also distributed across all GPUs. This reduces the memory requirements by 6 to 8 times
- The overhead is that this requires additional synchronization via reduce-scatter and all-reduce
- <img width="1376" height="747" alt="image" src="https://github.com/user-attachments/assets/5d4efa76-7b33-44ad-a36b-37238ceaadb5" />
- Zero-3  - Here, we would also distribute the weights across all the GPUs. Hence, we keep only a subset of weights, gradients, and momentum terms on each of the GPUs
- This reduces the memory requirements by 50 times, but the overhead is that this requires additional synchronization via reduce-scatter, all-reduce, and all-gather
- <img width="1425" height="790" alt="image" src="https://github.com/user-attachments/assets/0eca8022-95d3-4062-bcde-9d249ee16730" />
- Full shard data parallelism is an updated version of Zero-3 which is less synchronization-heavy. This is achieved by grouping certain operations before trying to synchronize
-<img width="1364" height="588" alt="image" src="https://github.com/user-attachments/assets/ab7b668b-5d14-4590-8750-cd909e047453" />
- In hybrid sharding, FSDP is implemented on GPUs close by in nodes, and regular data parallelism is performed for distant nodes
- So with a large number of GPUs(M), the memory requirements of the network parameters (without activations) come down to 16/M.

# Day 146 - 11/08/2026
## Ethics in AI
- Traditionally, AI has been characterized as either Good or Evil. This has been portrayed in various movies such as 2001 a space oddessey, Terminator, The Matrix, Big Hero 6, and so on.
- The actual role of AI in society is more complex, such as autonomous vehicles getting confused in certain situations
- Autonomous vehicles have been known to have accidents involving human fatalities, but their stats are much lower than human drivers causing death.
- Assisted use of AI rather than full autonomy provides the best value till now.
- It is really important to have unbiased AI. Since AIs are trained on inherently biased datasets, AI is known to have bias during rental, loan, and CV screening processes
- The public scepticism about AI, therefore, is greater than their enthusiasm to adopt it. Hence, this is a very nuanced and complex problem to deal with.

# Day 145 - 10/08/2026
## Distributed Training - Model Parallelism
- Split model across GPUs
- Split along layers - Pipeline parallelism, dividing the model horizontally
  1. Each GPU holds a particular layer, with layer 1 holding the dataset. This also accounts for any skip connections
  2. The activation of each layer is passed across GPUs, and the backpropagation passes the gradient back across the GPU network
  3. This split happens by hand, as the model needs to be split to have relatively equal weights, and the split needs to be done where there is relatively small communication overhead
  4. <img width="1410" height="740" alt="image" src="https://github.com/user-attachments/assets/a4fe454a-1e05-4ecc-853b-f28d5704c113" />
  5. This approach suffers from bubbles where the GPUs are idle while waiting for upstream and downstream GPUs to finish their work
  6. This can be addressed by creating microbatches so that batches can be processed in parallel while waiting for the inputs/outputs of the previous layer
  7. <img width="1402" height="659" alt="image" src="https://github.com/user-attachments/assets/fcb42c33-ca70-4e11-a64b-d05d3a28f36b" />
- Split across layers - Tensor parallelism, dividing the model vertically
  1. Incredibly difficult and complex to achieve, is rarely used now
- Low memory use (bubbles), lower throughput

# Day 144 - 09/08/2026
## Distributed Training - Data Parallelism
- To accommodate training of models whose memory bandwidth is more than the GPU size, we use a multi-GPU setup
- One model copy per GPU and splits data among all GPUs
- Synchronization of model weights happens as gradients are sent to the server and received back after synchronization
- <img width="1385" height="778" alt="image" src="https://github.com/user-attachments/assets/561463ce-83b7-4519-a40b-7144552bc616" />
- This actually speeds up due to parallel processing of data
- Synchronization is slow as network speed and GPU computation speed can vary
- The model still needs to fit on the GPU
- To get around the problem, we use all-reduce to accumulate gradients from each GPU and then add and synchronize them back in each model
- There is no longer any central server component
- <img width="1377" height="753" alt="image" src="https://github.com/user-attachments/assets/27f22abe-883c-42bb-8b67-9047c1eb4b69" />
- High memory use, high throughput
  
# Day 143 - 08/08/2026
## Training with Bfloat16
- Earlier, the master weights were kept in 32 bits, which were then cast down to float16.
- The weights, gradients, and activation calculations were all done in 16-bit precision.
- Once the calculation was done, the weights were upcasted to 32 bits
- <img width="1388" height="719" alt="image" src="https://github.com/user-attachments/assets/365a225a-8887-4cfb-bed1-7e6c3b381994" />
- Certain operations, like normalization, are not calculated well in lower precision. Hence, we use autocast (which knows which functions do not work well with lower precision) to convert float16 to higher precision, compute these operations, and typecast it back to lower precision
- For lower-bit floating-point precision, underflow occurs when gradients are so small that the gradients cannot be represented by 16-bit precision.
- So the idea is to multiply and amplify the loss with a large number like 2^16 and then compute it.
- If this overflows, then we ignore that gradient and use a lower gradient scale
- So ideally, the weights and 2nd Momentum should be in 32 bits, while reducing the gradient and 1st momentum to 16 bits
- <img width="1375" height="751" alt="image" src="https://github.com/user-attachments/assets/a4c188a8-7648-4399-a5e6-9811e5ce9537" />

# Day 142 - 07/08/2026
## Mixed Precision training
- For an N-parameter model, you will have to use 16N bytes of memory to train the model. So a 1 billion-parameter model would ideally need 16 GB of VRAM to train it.
- <img width="1358" height="718" alt="image" src="https://github.com/user-attachments/assets/e50813c6-0752-4566-8712-268a1e986d3b" />
- A float32 precision contains a sign with 1 bit, an exponent with 8 bits, and a fractional part of 23 bits
- A float32 is enough to cover an LLM's parameters, weights, gradients, and activations for a model like Llama 3.1
- A float16 precision contains a sign with 1 bit, an exponent with 5 bits, and a fractional part of 10 bits. This restricts the max and min range
- A bfloat16 precision contains a sign with 1 bit, an exponent with 8 bits, and a fractional part of 7 bits. This has a big range, but the precision suffers
- Matrix multiplication can be implemented in block form; switching from float32 to bfloat16 ensures that speed is up by a factor of 2, as twice as many bfloats can fit into the block compared to float32
- <img width="1386" height="711" alt="image" src="https://github.com/user-attachments/assets/bb52b8d5-a877-48ad-bf20-2d32ca84d62b" />

# Day 141 - 06/08/2026
## Training Large Models
- Pre-2012, we had limited compute, so most of the time went into fitting the model to this limited CPU compute with efficient algorithms
- From 2012 to 2018, we had single-GPU-based networks which could learn better than hand-engineered features
- Better optimization techniques like AdamW were invented at this time
- From 2019 to 2022, we had multi-GPU architectures. Attention-based models gained momentum
- Instead of GPUs, GPU memory became the main bottleneck
- Post 2022, training is not multinode but multi-GPU. Now datasets have become just data, as the entire internet is the data source
- There has not been any fundamental infrastructure change for the last few years.
- The field has now evolved such that, from trying to fit models to limited compute to finding algorithms to utilize the massive compute, the focus has again shifted to managing infrastructure to utilize the established algorithms
- <img width="1354" height="743" alt="image" src="https://github.com/user-attachments/assets/c46bc3cc-dd5a-4c57-975a-f5caffb08443" />
- As models are made larger, they always get better.
- For an N-parameter model, you will have to use 16N bytes of memory to train the model. So a 1 billion-parameter model would ideally need 16 GB of VRAM to train it.
- Without optimization, it takes 16N, but with all optimization it will just take 1N - 2N

# Day 140 - 05/08/2026
## GPUs - Memory Bandwidth
- Node-to-node communication is 50 GB/seconds
- GPU-to-GPU communication within a mnode is 900 GB/second
- GPU main memory to SM shared memory is 3.35 TB/second
- Computation is 130 - 1000 teraflops per second
- So for each memory load of a floating-point read, there can be 100 floating-point operations

# Day 139 - 04/08/2026
## GPU - Mental Model
- Computation from a floating-point operation is much faster than reading the data from shared memory
- For calculating a maxpool operation, it takes 100 times more time for a memory read compared to a calculation
- All cores inside a streaming multiprocessor can only do the same operation. So often we waste computation when it is not required.
- So instead of using 2 loops to calculate max pool, we can do it using 1 loop and execute that operation in parallel through all the GPUs
- <img width="872" height="478" alt="image" src="https://github.com/user-attachments/assets/483871fc-f2c2-4480-99a2-f933a83b4093" />

# Day 138 - 03/08/2026
## GPU Architecture - Part 1
- GPUs are massively parallel processors
- A GPU consists of 132 streaming multiprocessors (SM)
- Each multiprocessor contains 4 warps; each warp can execute I program at a time
- Each warp has 32 FP32 cores, which can do matrix multiplications
- Each core in an SM shares the L1 memory ( generally 228 KB) caching  as well as shared read and write.
- A GPU node connects 8 - 16 GPUs, generally connected via an NV link
- 40K of these generally create an entire datacenter, which can consume up to 40% of the energy of a nuclear powerplant

# Day 137 - 02/08/2026
## Training deep Network
- Loss Function
  1. Regression - L1, MSE Loss
  2. Classification - BCEWithLogitsLoss, CrossEntropyLoss
- The training objective is to minimize the average loss difference between the parameters and the true labels truth
- Gradient Descent uses automatic differentiation and feeds it to the optimizer
- Optimizers change the model weights to fit the model to the labels better
- Adam/AdamW optimizers add twice as many parameters to the model as it tracks 2 momentum terms. AdamW has an additional decay parameter

# Day 136 - 01/08/2026
## Structure of deep networks
- At its core, Deep networks are a big differentiable function, which is a combination of simple functions stacked on top of one another
- Its parameters are going to be learned using gradient descent.
- Elements of a deep network include
  1. Linear Parameters - convolution and linear layers
  2. Non-linear Parameters - activations, attentions, pooling, normalization
- Linear layers are easy to compute and have trainable weights, whereas non-linear layers have very few trainable parameters but are difficult to train
- These elements can be stacked on top of one another in blocks. These blocks include
  1. Multi-layer perceptron - These are Linear - Activation - Linear blocks. These are extremely flexible, as any function representation can be learnt using these blocks; however, these can then have huge parameter size and can lead to massive overfitting of data, and hence these are used in small blocks
  2. Multi-Head Attention Blocks - These are linear - a group of single-head attention - linear layers that are primarily used in transformers
  3. Transformer blocks - These are multi-head attention tagged to MLP
  4. Convolution block - Convolution - activation - convolution, primarily used in CNN networks.
- <img width="1175" height="687" alt="Screenshot 2026-08-10 at 12 47 00 PM" src="https://github.com/user-attachments/assets/d2883b8a-f0bf-4944-8448-9f015f1896ac" />
- CNNs are used to process image data and are used with attributes like striding, receptive fields, up-convolution, and so on.
- Transformers work on a varied set of tokens and use positional embeddings to order the relative positions.
- For input transformation, real-valued inputs can be fed through the network AS-IS, whereas categorical values can either be one-hot encoded or vector embedded.
- For output transformation, real-valued outputs can be produced AS-IS. For categorical outputs, we need classifiers to classify the data.

# Day 135 - 31/07/2026
## Deep Learning - Summary
- Made deep networks
- Residuals and normalizations make networks even deeper
- Finally applied the concepts to CNNs and Transformers in a real-world problem.
- This foundation is from 2012 to 2022. Now these concepts are applied to real-world problems, as all the basics have been covered with these foundations
- Broader Application area of Geology, Medicine, biotech, agriculture, etc.

# Day 134 - 30/07/2026
## Making it all work Part 2
- To stop overfitting, we can save the model at the point it performs the best or every few epochs
- Even after achieving 100% training accuracy, validation accuracy can still go up
- If Validation accuracy does not increase, the first thing that can be tried is to add more data. This can be done by synthetically creating more data from the already existing dataset.
- This includes random resize crop, random horizontal flipping, and many more. Random crop ensures that the model is never trained on the ssame image again, as it will always train on a cropped version of the image
- We can add normalization to both the train and validation datasets
- We can also add weight decay to the optimizer

# Day 133 - 29/07/2026
## Making it all work Part 1
- Use TensorBoard to visualize the data and add observability
- We can use the summary writer from TensorBoard to add graphs, and then it can be run as a separate server
- This can then be used to view the structure of the network and then the progress of the loss and accuracy
- We can use add_scalar with global step to view time series loss and accuracy after putting the model in eval mode

# Day 132 - 28/07/2026
## Training a transformer in PyTorch
- With the base transformer in place, the next thing to do is add relative positional embeddings, which we got from the attention mask.
- At the same time, we would do Causal masking to mask out any attention that would look into the future by adding a parameter that is the number of heads times the length of the relative positional embedding
- Then we added a self-attention operation (by calling the `MultiHeadedAttention` class and supplying it the previously defined attention mask
- For the transformer layer, we take the raw ASCII code and embed it into a higher dimension
- Then we have the transformer layer in between with the desired number of such layers
- At last, we add the linear layer at the end to take the transformer output and get the predictions out.
- While training, it is necessary to add a special start and end token to identify where to start and stop.
- After setting up the loss and optimizer function, we give the previously generated tokens and get the next character prediction.
- For sampling, we just need to predict one token at a time until the model predicts 0 (that is the start token)

# Day 131 - 27/07/2026
## Application of Transformers
- Classification using a single classification token by providing attention to all other tokens
- Translation is another application of transformers
- Translation or Sentence generation in general is done using autoregressive predictions, where to predict the next word, the input query and previously generated words are all taken into context to generate the current word
- Masked attention is necessary to prevent the model from cheating during training so that it predicts what the next word is and repeats it over and over. This is stopped by applying a mask so that it can only see words that were already predicted
- One-word prediction training is a very slow process. To get around this, teacher forcing is used where both the input tokens and output tokens are fed altogether during training. So the model never learns 1-word prediction during training. Practically, this has not been observed to cause any issue during inference time.
- <img width="920" height="530" alt="image" src="https://github.com/user-attachments/assets/dbef2227-a760-4354-be07-1fd72ac12e9e" />
- There are 3 types of transformer architecture, i.e., encoder-only, decoder-only, and encoder-decoder.
- <img width="1349" height="659" alt="image" src="https://github.com/user-attachments/assets/65b14f5b-96eb-41da-a814-e60fec409766" />
- Transformers can now process words (language) and image patches (Vision Transformers), and can be continuous or discrete

# Day 130 - 26/07/2026
## Transformer Architecture in PyTorch
- This comprises a multi-head attention layer to start with as the first self-attention layer
- A multi-layer perceptron follows this
- We should add normalization layers to both input and output layers
- The [0] index in the self-attention layer is to get the result of the attention operator, rather than the attention weight [1].
- Residual connections are used by adding the layers to x
- <img width="1094" height="506" alt="image" src="https://github.com/user-attachments/assets/07739096-751e-4bdf-b523-cad59135007e" />
- This can be invoked by a construct as below
- <img width="973" height="407" alt="image" src="https://github.com/user-attachments/assets/c8a9287c-57ff-4f7f-a507-fd2fa6a218a8" />

# Day 129 - 25/07/2026
## Transformer Architecture
- A transformer block essentially comprises 1 layer of multi-head attention followed by 1 layer of a multi-layer perceptron
- To avoid vanishing gradients and activations, residual connections and normalizations are added
- <img width="1235" height="586" alt="image" src="https://github.com/user-attachments/assets/f1eb6ed0-b303-479a-81cd-cbec3d6f1260" />
- These layers are repeated over and over again after feeding in the embedded sequence
- We can add a linear layer by adding a token and using it to predict sentiment
- <img width="1333" height="650" alt="image" src="https://github.com/user-attachments/assets/d709f1f6-0a37-4f03-b227-9fb02b939106" />

# Day 128 - 24/07/2026
## Positional Embedding in PyTorch
- If we use the identity function as positional encoding, which are the raw coordinates, then the network does not learn well
- We can define a positional embedding class where we first define frequencies in a gap of 2
- torch.arange(0, embed_dim, 2) creates a list of even numbers: [0, 2, 4, 6, ...] up to embed_dim. This gives one number per pair of dimensions in the embedding.
- Dividing by 2 and passing through exp(...) converts those numbers into a set of different frequencies — some very fast-oscillating, some very slow.
- The intuition: just like a clock has a second hand (fast), minute hand (medium), and hour hand (slow), this creates many "hands" spinning at different speeds. Combining all of them lets the model uniquely encode any position, similar to how a clock's three hands together can represent any time of day.
- self.freq stores this whole bank of frequencies, one per dimension-pair
- In forward, x is the input — the comment says shape is B x 2, meaning a batch of position values (like position indices 0, 1, 2, 3...).
- x[..., None, :] * self.freq[..., None] — this multiplies each position value by every frequency in the bank. It's the "how far around the clock has this hand turned" calculation: position × speed = angle.
- torch.sin(x) and torch.cos(x) — for every one of those angles, compute both the sine and cosine. This is exactly the same math as the rotation matrix in the RoPE slide you looked at earlier — sine and cosine pairs describe a point going around a circle.
- torch.cat([...], dim=-1) — glue all the sine values and all the cosine values together into one long vector.
- .view(...) — reshape everything back into a clean, flat embedding vector per position.
- <img width="1028" height="299" alt="image" src="https://github.com/user-attachments/assets/3e12b5b1-8638-4866-a96f-cacf066b13fa" />
- Finally, this encoding just needs to be applied in front of the network
- <img width="553" height="448" alt="image" src="https://github.com/user-attachments/assets/e069a806-0af4-4069-97e8-af3675330804" />

# Day 127 - 23/07/2026
## Positional Embedding Part 2
- Another option for learning positional embedding is to just use Random weights
- This will not work well when the train and test sequences vary
- Patch embeddings in Vision Transformers are an example of this
- <img width="1359" height="576" alt="image" src="https://github.com/user-attachments/assets/15b3e5c7-bb62-4d20-8be3-672130e0a127" />
- Rotary Positional Embeddings have started to emerge as the one positional embedding to rule all positional embeddings
- They are built on absolute positional embedding, but once we compute the attention operation on it, it will result in relative positional embedding
- It's just a mathematical way of saying "rotate this vector by an angle tied to position m"
- <img width="1390" height="723" alt="image" src="https://github.com/user-attachments/assets/9b9c505b-5a28-4585-927d-6baf29897f16" />
 - Why "Both Absolute and Relative"
  1. Absolute position: each word knows its own exact spot (word 1, word 2, word 3...) because each gets its own unique rotation angle.
  2. Relative position: here's the elegant part — when the model later compares two words (say, word 5 and word 8, a query and a key) to see how related they are, the math works out so that only the difference between their positions (5 minus 8 = 3) actually matters, not their absolute positions. So the model automatically learns "these two words are 3 apart" without being explicitly told — it's baked into the geometry of the rotation.
- Positional Embeddings are used in LLMs as well as implicit functions

# Day 126 - 22/07/2026 Part 1
## Positional Embedding
- Attention is permutation-invariant, so sequences like my kids like movies and movies like my kid represent similar values.
- Positional Embedding does exactly that. It takes into account the input value of X and adds position information in that
- <img width="1232" height="743" alt="image" src="https://github.com/user-attachments/assets/e26eaeb2-3aa2-42d4-9327-f653b4b2282c" />
- Normal number-based positional embeddings do not scale well, as it is difficult to learn the positions.
- A better approach is to use frequency-based encoding (Sinusoidal positions) to represent the ordering.
- The closer tokens have larger values, whereas tokens far away have smaller values.
- <img width="1337" height="710" alt="image" src="https://github.com/user-attachments/assets/370770a9-def4-4939-9443-121d36334e10" />

# Day 125 - 21/07/2026
## Multi-head attention in PyTorch
- In a custom implementation, first we need to provide the layer configs for the linear layers associated with KQV
- <img width="758" height="268" alt="image" src="https://github.com/user-attachments/assets/010de187-16c1-42e1-ba92-54661a0dc464" />
- After that, the projections can be divided into the number of attention heads. It's done here using rearrange
- Then raw attention scores are calculated using the dot product on Q and K
- Finally, attention is calculated using softmax and then multiplied by the value to get the result
- <img width="970" height="372" alt="image" src="https://github.com/user-attachments/assets/280afb2c-f656-4cc1-9e81-568728cf6dcc" />


# Day 124 - 20/07/2026
## Multi-head attention
- In its basic form, each element in self-attention is going to attend to only itself, as it is closest to itself
- The solution is to multiply an arbitrary weight matrix to Q, K, V so that weights are now different and they can attend to different elements
- <img width="1179" height="590" alt="image" src="https://github.com/user-attachments/assets/c4e6b1fc-0949-4c47-84dd-a3a3cebb0da9" />
- Multi-head attention is just having multiple such weight matrices, each with the same KQV and learning something different. In the end, all of them are concatenated and run through another linear layer.
- <img width="1277" height="651" alt="image" src="https://github.com/user-attachments/assets/4d7e65d2-fd43-4280-8eca-bf835f0749f1" />
- Each weight matrix is known as an attention head.

# Day 123 - 19/07/2026
# Attention
- Attention is like convolution but works on a variable input sequence
- It works well when we apply it in sequence
- It takes a set of feature vectors, identifies the relationship between them, and outputs a stronger representation
- There are 3 inputs to attention: query, key, and value. This can be equated to a DB query with a key to retrieve a value.
- The query will look at all the keys in the sequence and calculate the weighted average of the values with all of them. So close keys will have more weight than those that are far away
- <img width="1348" height="716" alt="image" src="https://github.com/user-attachments/assets/a67f88ca-4956-472a-a3e1-c0e95818764f" />
- For the language task, we can break the words into tokens and then embedd it. Then we take this embedding and pass it through attention, where all keys, values, and queries are the same embeddings
- Self-attention has the Q, K, and V from the same input, whereas Cross Attention has separate inputs for Q and separate inputs for K and V
- <img width="1331" height="705" alt="image" src="https://github.com/user-attachments/assets/cd6afaef-ace7-4161-8a4d-dde426b86873" />
- Self-attention is used in NLP tasks, whereas cross-attention is used in computer vision, where a language model can represent a visual element

# Day 122 - 18/07/2026
## Transformer
- Convolutions are good at parsing repetitive patterns in a sequence but are not good at variable sequence lengths
- Transformer helps to parse variable sequences of input 

# Day 121 - 17/07/2026
## A Practical Guide to Deep Network Design
- Based on continuous or discrete prediction, the loss function is chosen accordingly
- <img width="627" height="282" alt="image" src="https://github.com/user-attachments/assets/2512960b-a500-4f12-8315-e8937720f9b7" />
- `CrossEntropyLoss` can also be used for binary classification
- Activation function should be ReLU. Leaky Relu/Gelu should only be used if ReLU does not work
- For optimizer, Momentum should always be 0.9, batch size should be as large as possible, and Learning rate should be chosen by hand

# Day 120 - 16/07/2026
## Deep Networks in PyTorch
- Every model class should start with nn.Module
- The constructor should call `super().__init__()` always in the beginning
- All network parameters should be defined in the constructor
- After the `__init__()` forward method should be used to call the network
- <img width="831" height="508" alt="image" src="https://github.com/user-attachments/assets/33485a27-0a36-4a67-8fda-4669816a6978" />

# Day 119 - 15/07/2026
## Variance Reduction in SGD
- Convergence rate generally depends on the variance of gradients in optimizers
- Introduce batch size to average various gradients for the overall gradient updates of the batch
- <img width="1312" height="540" alt="image" src="https://github.com/user-attachments/assets/d3f803fd-283f-4cfe-833f-7577985354c6" />
- Mini-batch should be as large as it can fit on a GPU
- Momentum calculates the average gradients based on the running average of all previous gradients
- <img width="1343" height="498" alt="image" src="https://github.com/user-attachments/assets/d18f7461-daa0-4794-b7b6-ce1811d54257" />
- Momentum (0.9) will lead to convergence as fast as normal Gradient Descent but will not be very computationally expensive

# Day 118 - 14/07/2026
## Hyperparameters
- Optimizers can optimize any parameters whose gradient can be calculated
- Any parameters that are not learned by optimizers are hyperparameters
- Examples include epochs, learning rates, model architecture, loss function
- Hyperparameters should be set manually by hand based on model performance. This is referred to as Graduate-Student Descent, as graduate students become adept at training these networks

# Day 117 - 13/07/2026
## Training a Deep Network in PyTorch
- `transforms.compose()` creates a pipeline that we can use to transform the data, like resizing and then transforming to tensors
- We can then use a data loader to load the training dataset in batches, shuffle it, and change some other data loading configurations
- Dataloader is an iterator, so this can be used in a for loop to load the images.
- There are 2 loops: 1 for the dataloader for the number of epochs and then the outer loop for the number of epochs
- We need the loss as CrossEntropyLoss, SGD as the optimizer with learning rate and momentum
- Then we define a model with the number of layers as a parameter. The idea is to take the input channels and then pass them through the number of layers and finally predict the number of classes. We will need to define the forward function, which will encapsulate the call to the model
- <img width="803" height="424" alt="image" src="https://github.com/user-attachments/assets/9c6ea776-4be3-4c73-9a70-fa44a8b6aea4" />
- Within the dataloader loops, we need first to load the dataset and labels (on the GPU if available), then call the model on the dataset, then predict the loss with the loss function, call `zero_grad()` on the optimizer, do backpropagation, and then take a step on the optimizer
- <img width="805" height="497" alt="image" src="https://github.com/user-attachments/assets/7e1608ab-d3ec-4a06-8c7f-8f9385407302" />


# Day 116 - 12/07/2026
# Overfitting Part 2
- Transfer Learning is used when the dataset is small and to fine-tune the model on smaller data
- Transfer learning works because inputs can be quite similar and the patterns are the same. The initialization is also well done, so the learnings are very effective.
- Overfitting happens layer by layer. Dropouts will break the reliance between layers by randomly switching off neurons
- While using dropouts, `model.eval()` needs to be invoked.
- For a CNN, dropouts can only be called before the 1*1 convolutions (fully connected layer) at the end, as receptive fields make it difficult for dropouts to work.
- Add regularization (weight decay) to the optimizer to prevent the model from blowing up (exploding gradients)
- Use ensembles of models by fitting multiple smaller models to the same data and then take the average of these small overfitted models.
- Because of Jensen's inequality, the loss of ensembles will always be better than the loss of individual models
- <img width="1351" height="528" alt="image" src="https://github.com/user-attachments/assets/9becef2f-be21-4b86-9949-ccaa27a7486a" />

# Day 115 - 11/07/2026
# Overfitting Part 1
- To prevent overfitting, we need to split the dataset between train, test, and validation. General split is 70, 15, 15
- Test set in purest form should only be used once
- Random sampling should be used during train-test split
- Sometimes training and validation can be highly correlated, like automated driving, etc where images are very near to each other
- To check for overfitting, we can plot train and validation accuracy to check for parameters
- Test set checks overfitting of hyperparameters (number of layers, dimensions), etc.
- We overfit as it finds patterns in the same data repeated over multiple epochs. In extremely high dimensions, it is extremely easy to draw decision boundaries and segregate classes, leading to overfitting
- Ways to prevent overfitting - early stopping, collect more data (data augmentation)
- Unsupervised data Augmentation is used to train models without any labels
- <img width="1243" height="688" alt="image" src="https://github.com/user-attachments/assets/12b570e3-ada7-4906-9b98-77f69a9b2d61" />

# Day 114 - 10/07/2026
## SGD in PyTorch
- SGD should be paired with CrossEntropyLoss
- SGD needs another loop over GD to loop through all the images individually
- The Loss is relatively high, which can be fixed by 2 ways: reducing the learning rate and implementing batch sizes
- We can also add momentum for faster convergence. The learning rate should be relatively lower; otherwise, the network might explode.
- <img width="908" height="563" alt="image" src="https://github.com/user-attachments/assets/39617d6f-2551-4dd5-81cb-8880fa446122" />
- The batch should be loaded using a data loader

# Day 113 - 09/07/2026
## Stochastic Gradient Descent
- Gradient descent can be very slow if the dataset is large
- SGD takes a step for all data elements in an epoch without waiting to average the entire dataset
- <img width="1197" height="512" alt="image" src="https://github.com/user-attachments/assets/6caaefb2-4794-4684-a503-26246c90f4d7" />
- Gradient descent computes the gradient over the entire data set, while stochastic gradient descent takes a step every time it computes a gradient.
- Sometimes gradients will take steps in the wrong direction, but overall, it will converge to the local minima
- <img width="1315" height="646" alt="image" src="https://github.com/user-attachments/assets/d24118b1-4807-43d2-b8ac-3b87d4c774d3" />
- If the variance of gradients for individual data elements is very large, SGD will take similar time as GD, but for other cases it will be faster.
- <img width="1353" height="517" alt="image" src="https://github.com/user-attachments/assets/0a20c254-85dd-456c-bf68-b56a9f97a3c6" />

# Day 112 - 08/07/2026
## Loss Functions
- Loss function seeks to minimize the gap between the output that the current model has produced and the expected output
- In optimization, we always look at expected/average loss
- <img width="314" height="507" alt="image" src="https://github.com/user-attachments/assets/db44b1ff-2ad2-4b44-aa37-681abdbeecf1" />
- For regression, the loss classes considered are L1 and L2 (MSE) losses.
- For classification, the binary cross-entropy loss is used. Log is taken on sigmoid as it helps while training with gradients
- BCEWithLogitsLoss is better than BCE as the log of 0 is undefined, and it can lead to numeric issues when probabilities are close to 0 
- For multi-class classification, softmax is used. To avoid the problem of log(0), PyTorch defined the binary cross-entropy loss

# Day 111 - 07/07/2026
## Advanced training Part 2
- ADAM is mathematically wrong, but it works extremely well in practice
- ADAMW adds a weight decay to keep the growth of gradients in check
- LION can be thought of as a combination of ADAM and SGD. It is slightly more memory efficient than ADAMW but is sensitive to batch sizes
- <img width="919" height="142" alt="image" src="https://github.com/user-attachments/assets/6445f62c-f206-42a5-a608-cd968770e910" />
- At a minimum, the learning rates for these optimizers need to be set at least once. This is empirical, i.e., train for a few epochs and then measure validation accuracy
- Learning rates can be scheduled to start with a high learning rate and then reduce it when it does not learn more
- Step, linear, cosine, cyclical. Cosine is the industry standard. Cosine schedule with warmup works well.
- <img width="542" height="363" alt="image" src="https://github.com/user-attachments/assets/04b5323c-a92e-4b95-9655-ae6ddb0c3f77" />
- Bigger batch sizes converge fast. If you double your batch size, you can double your learning rate. But this requires a lot of GPU memory

# Day 110 - 06/07/2026
## Advanced training Part 1
- For SGD, we will have to tune the learning rate manually
- For a large step size, the gradient shoots up, and the loss shoots up as well.
- One way to handle this is to manually check which maximum steps do not create spikes
- But this is a lot of work if there are multiple steps
- RMSprop averages the ratio of all gradients to their magnitude
- Adam updates this by taking the running average of weights and the running average of momentum and dividing them
- <img width="1305" height="345" alt="image" src="https://github.com/user-attachments/assets/fd07ee8a-2cb6-4833-ab81-a1b6fe05f220" />
- Both the running averages are divided by some correction terms to avoid the running average growing over time. This is true, ADAM.

# Day 109 - 05/07/2026
## Advanced Network Design Part 2
- Initialization should be done randomly
- Xavier and Kaiming Initialization can be used for a random Gaussian distribution multiplied by the weight matrix and their standard deviation
- The initialization for Kaiming depends on the standard deviation of the weights being 2/the number of inputs
- Kaiming is the default Python initializer

# Day 108 - 04/07/2026
## Advanced Network Design Part 1
- Clean the data and standardize the data
- Normalize the network by subtracting the mean and dividing by the standard deviation
- With random initialization, if the data is skewed towards the positive direction, the network does not learn very well. Hence, normalization is required by subtracting the mean
- If the input is imbalanced, i.e., one is very large than the other, then it is recommended to normalize using standard deviation
- Never initialize all weights to 0, as it will backpropagate the gradient of all 0s and become 0. Only a 1-layer network or the last layer can be initialized to 0 (if used with SGD)
- All the same non-zero values are not a good idea, as all the activations will have the same value and the same symmetrical updates

# Day 107 - 03/07/2026
## Making it work
- A model pipeline with a linear flow will never give a correct result; it always has to be iterative.
- There are 3 things to pay attention to when fine-tuning a pipeline
  1. The pipeline should be iterative
  2. The optimizer should train well
  3. The model should not overfit
- To ensure that these stays inline, rigorous metrics should be defined and calibrated, and performance should be measured against this baseline

# Day 106 - 02/07/2026
## Dilation and Upconvolution in PyTorch
- Dilation can be added in a Con2D by setting `dilation=2` and so on
- Up-convolution can be achieved using the `ConvTranspose2D` module
- <img width="1114" height="344" alt="Screenshot 2026-07-08 at 12 16 08 AM" src="https://github.com/user-attachments/assets/9593e791-9848-4791-a3ff-87bfe369e92d" />

# Day 105 - 01/07/2026
## Dilation and Upconvolution
- Striding decreases the resolution by shrinking the image
- Dilation is the method of padding 0s in between the kernel and keeping the parameter count the same, though this is very slow
- <img width="1038" height="569" alt="Screenshot 2026-07-07 at 11 49 52 PM" src="https://github.com/user-attachments/assets/d7475468-bb71-40f3-a9e5-923d8be535d0" />
- Dilatation does not discard any pixels; it just skips them. Hence, the resolution remains the same. 
- Upconvolution works by introducing 0s within the input pixels before convolution
- <img width="1040" height="589" alt="Screenshot 2026-07-07 at 11 58 10 PM" src="https://github.com/user-attachments/assets/9143b688-bd0c-4811-90cd-40f32a9e763e" />

# Day 104 - 30/06/2026
## Deep Representation
- CAM and Grad CAM help to see what a network looks at
- Network Dissections organizes internal activations along categories/concepts
- At each layer, the network visualizes interesting patterns

# Day 103 - 29/06/2026
## Convolutional Networks in PyTorch Full
- The first channel should be separate from the block and should have its own parameters
- Then the block should be repeated, and the channels should be increased based on the striding factor
- The final layer should be a 1*1 convolutional network.
- <img width="970" height="520" alt="Screenshot 2026-06-29 at 1 17 09 PM" src="https://github.com/user-attachments/assets/f5132ddc-45ae-4a68-b3ee-27c4582b5945" />
- Within the block, we can define multiple conv and non-linear blocks as required.
- <img width="1016" height="459" alt="Screenshot 2026-06-29 at 4 15 09 PM" src="https://github.com/user-attachments/assets/58d83f64-7bad-4a08-9fd0-57292a5e409a" />

# Day 102 - 28/06/2026
## Design principles of a convolution network
- Striding with a small kernel size is not recommended, as that will shrink the image and reduce the activation functions
- To counter this, the first layer is generally blown up from an input channel of 3 to around 64 filters, to identify various patterns initially.
- To counter the growing parameters, usually the Kernel size is kept quite large (7 to 16), and so is the stride size(2-16)
- For all other layers, the kernel needs to be kept small <=3
- For example, an 11*11 conv effect can be achieved by 3 simultaneous 3*3 kernels with much fewer parameters
- Apart from the first block, create a block of convolution that works, and repeat it over and over again
- <img width="1147" height="579" alt="Screenshot 2026-06-29 at 3 30 17 PM" src="https://github.com/user-attachments/assets/68167225-6463-4780-8181-69c9b31fe98d" />
- Ensure that it is all convolutional and only add the global average after the last layer, after the classification is done.
- The ideal convolutional design is as follows
- <img width="955" height="477" alt="Screenshot 2026-06-29 at 3 34 23 PM" src="https://github.com/user-attachments/assets/af9bc544-5c05-4ef4-9475-cfd5b4a82c2c" />


# Day 101 - 27/06/2026
## Pooling
- It is not always necessary to apply only a linear operator to the Kernel patches. Pooling is one technique that can be used.
- Pooling is the technique to apply any arbitrary function to patches apart from Linear transformations
- For max and average pooling, we will have stride and kernel size, but output channels and grouping, as they were specific to linear transformations
- Max pooling is taking the channel-wise max over the input patches
- <img width="1143" height="529" alt="Screenshot 2026-06-29 at 2 37 05 PM" src="https://github.com/user-attachments/assets/ab0b01e1-dfaa-4f42-8ada-b13b60d43a43" />
- Average pooling works just like MaxPooling, but instead of max, it takes channel-wise average
- Global pooling is done on the entire image and condenses the value to just 1 channel. As listed below, Global Pooling can also be used at the very end of a convolutional network till today
- <img width="501" height="492" alt="Screenshot 2026-06-29 at 2 39 59 PM" src="https://github.com/user-attachments/assets/d46b22f7-d2dd-4724-ab4f-5a7f0ec20a81" />
- Pooling used to be quite popular, but is no longer used as CNN structures have changed.

# Day 100 - 26/06/2026
## Convolutions in PyTorch
- Conv1D is used for time series forecasting, Conv2D is used for image classification, and Conv3D is used for videos
- For Conv2D, we provide 5 inputs, i.e., input channels, output channels, Kernel size, stride size, and padding size
- A simple convolution network can be designed as follows:
- <img width="993" height="432" alt="Screenshot 2026-06-29 at 1 45 55 PM" src="https://github.com/user-attachments/assets/2bef3f95-502c-455d-8a43-67386e2c1ee4" />
- Global Average can be done with an adaptive average pool 2D. Global Average Pooling. When you set the output to 1×1—nn.AdaptiveAvgPool2d(1)—each channel's entire feature map collapses to a single averaged value, giving you a C×1×1 tensor where C is the channel count.
- The receptive field of the output and the receptive field of the gradients have the same effects.
- An easy hack to create a similar tensor to an already existing tensor is to use that tensor and call new methods on it (like new_zeros). This ensures that the GPU/CPU transfer, etc., is not necessary.

# Day 99 - 25/06/2026
## Output Representation
- Any 2-layer deep network can represent a continuous function
- For binary classification, the last linear layer output (1 node) needs to be passed through a thresholding or sigmoid (sigmoid preferred as it is differentiable)
- <img width="1169" height="702" alt="image" src="https://github.com/user-attachments/assets/6480eb29-183c-49b5-b6e4-e382b24eff91" />
- For multi-class classification, the linear layer output (c nodes) needs to be passed through an argmax, one-hot, or softmax layer (softmax preferred as it is differentiable)
- <img width="459" height="259" alt="image" src="https://github.com/user-attachments/assets/a7230909-5c17-4972-be65-791f11e5b9c2" />
- To ensure differentiability and stability, we should output raw values from a neural network during training
- Output transformation is applied at inference time and not during training
- The main purpose of output transformations in a neural network is to convert raw values into whatever is necessary

# Day 98 - 24/06/2026
## Structure of convolutions
- Vanilla convolution networks shrink the output if the kernel size is more than 1. With padding, this issue can be mitigated.
- Padding should be done on all sides, and the padding value should be (Kernel size -1)/2. So, for a kernel size of 3, the padding should be 1
- If we want to increase the number of filters without increasing the overall parameter count, we have to reduce the height and width dimensions. The way this can be done is with striding.
- Stride and Kernel size are 2 different things. Striding increases the receptive field (the number of upstream neurons that a downstream neuron can see) by removing redundant connections from fully connected layers. The kernel size never changes. 
Below are the scenarios
  1. stride < kernel size (e.g., stride 2, kernel 3): windows overlap → every input connected, just less overlap. ← the demo and the usual case
  2. stride = kernel size (e.g., stride 3, kernel 3): windows sit exactly edge-to-edge → every input read exactly once, no overlap, still no gaps.
  3. stride > kernel size (e.g., stride 2, kernel 1): now windows can't reach each other → inputs 1, 3, 5… land in the gaps and connect to nothing. This is the picture you had in your head.
- <img width="798" height="738" alt="Screenshot 2026-06-29 at 1 24 00 PM" src="https://github.com/user-attachments/assets/a3f24b58-99d2-4e3f-9db2-e9d071efec9c" />
- <img width="793" height="753" alt="Screenshot 2026-06-29 at 1 24 31 PM" src="https://github.com/user-attachments/assets/683e8038-af4e-425d-aecc-9234606a23c8" />
- <img width="803" height="752" alt="Screenshot 2026-06-29 at 1 24 55 PM" src="https://github.com/user-attachments/assets/d2f1b597-70cc-412b-80c0-a7fb6cd4705e" />
- Group convolutions are similar to striding, where not all inputs contribute to all outputs. An Extreme case of groupwise convolution is depthwise convolution, where the number of connections is limited to mapping within the channel, followed by 1*1 convolution between channels.
- General values for striding are 2, and the kernel size is 3
- Increase the output channel only if you stride and increase the output channels by the striding factor.
- 

# Day 97 - 23/06/2026
## Convolutions
- Considering that there are 4096 different output classes, a 3*1024*1024 image to a fully connected output creates a 13B parameter model for only 1 layer.
- If we break the image into multiple sections and process them separately, since there will be no overlap between pieces, the context of the entire image will be lost
- So the solution is overlapping on patches, which is called convolution
- <img width="916" height="445" alt="image" src="https://github.com/user-attachments/assets/b253caa4-c29a-4894-a8a0-fc63d87df99b" />
- It is very fast, as the number of parameters is independent of the image resolution
- It is memory efficient, as with a 3*3 kernel, the 13B parameter becomes less than 500 parameters
- Receptive fields are based on the Kernel and define how deep networks can see
- <img width="452" height="341" alt="image" src="https://github.com/user-attachments/assets/38cfb5ff-58ce-4a66-b75e-f34ef08ea604" />
- Convolutions preserve spatial information, i.e., shifting or cropping the image has a similar effect on the output
- It is also rotation, scale, and shift invariant
- Essentially, the output channels can be thought of as filters where each filter identifies some specific characteristic in a conv layer

# Day 96 - 22/06/2026
## Residual connections
- With Normalisation, networks can only be trained 20 layers deep. Above this, the network stops training and subsequently performs worse on validations as well
- This is primarily because of the Random Gaussian initialisation, which has the effect of producing random values for weights after 20 -30 layers, so the network stops learning
- Residual network short-circuits this by adding the input to the output from multiple layers
- <img width="1245" height="596" alt="image" src="https://github.com/user-attachments/assets/0c3faa1c-4111-4f38-8dd6-984f93fe216a" />
- For this to work, the input and output should be of the same size, so we cannot have a tapered-shape network. The output layer can be added separately
- Gradients travel further, and the randomness of gradients is not that much because the input always normalises the output. So if some layers are dropped in between, the network still works
- Theoretically, the network becomes invertible, and sometimes, the network can have 1 global minima
- The cleanest way to integrate the residual connection is as follows
- <img width="794" height="491" alt="image" src="https://github.com/user-attachments/assets/02b31547-ebea-48e3-bbc2-a9bb2925013f" />
- <img width="663" height="412" alt="image" src="https://github.com/user-attachments/assets/d55bd2c8-c45a-4b3a-bcaa-fe023428416a" />

# Day 95 - 21/06/2026
## Normalization
- Deep networks suffer from the problem of vanishing gradients
- Normalisation prevents this by normalising activations and gradients, and normalising them with the mean and standard deviation
- <img width="252" height="106" alt="image" src="https://github.com/user-attachments/assets/e7026ba1-fc05-47be-a029-5130826223ea" />
- At test time, normalisation uses the same mu and sigma that were used in training
- Batch normalization normalizes all the input dimensions across all examples, keeping the channels constant
- <img width="921" height="261" alt="image" src="https://github.com/user-attachments/assets/78bb890a-f3f9-42f7-804b-1340f9facabc" />
- For Layer normalization, the normalization occurs for individual examples across all channels and is then averaged.
- <img width="676" height="184" alt="image" src="https://github.com/user-attachments/assets/2397d2a4-cf5c-4e83-b8f6-871ebe0ea628" />
- Group normalisation, which is a special case of Layer norm, is even more selective, where it splits the channels within groups and then normalises
- <img width="689" height="179" alt="image" src="https://github.com/user-attachments/assets/4ee512aa-e96f-4a9c-b9ce-8401f2ce1681" />
- We can add the normalisation either right after a linear layer or right after an activation
- We need to add scale and bias parameters when normalising right after a linear layer and before an activation, because the activation will set half of the activations to zero, as the mean is centred around 1, which means equal positive and negative activations. Post-activation does not have this problem; hence, it is easy. But the first approach is empirically found to be better than the second approach
- Normalisation handles badly scaled weights and activations, and gradients cannot vanish as eigenvalues are close to 1
- Even with just normalisation, a Neural network can be trained to be around 20 layers deep.

# Day 94 - 20/06/2026
## Vanishing and Exploding Gradients
- For a deep Neural network, the weights are generally multiplied as we proceed down the network. So as the network grows, the weights overshadow the actual input x
- <img width="1349" height="657" alt="image" src="https://github.com/user-attachments/assets/feaae1b4-5dc7-4a46-8eea-89fe314949e5" />
- If the weights are initialised to be large, then they become larger and larger and tend to infinity when the network becomes large. This creates the problem of exploding activations and gradients
- This can be addressed by reducing the learning rate and changing the initialisation
- If the weights are initialised to be small, then they become smaller and smaller and tend to 0 when the network becomes large. This creates the problem of vanishing activation and gradients
- There is no real remedy for a normal NN, other than tuning the learning rate, since it happens to all but the shallowest networks because of the random small weight initialisation. The only remedy is to change the network architecture.

# Day 93 - 19/06/2026
## Activation Functions
- There are various Activation functions to choose from. Depending on the scenario, any of the models can be utilised
- <img width="1298" height="620" alt="image" src="https://github.com/user-attachments/assets/a836ba49-a886-4eb9-99be-46cc925aecfe" />
- The simplest 1 is ReLU. It's max(x,0), so it has a 0 gradient for negative output and a 1 gradient for positive output. The only disadvantage is that if a function never produces a positive output, its gradient is always going to be 0
- Leaky ReLU max(x, ax) can fix this by choosing a very small alpha. If alpha is learned, it's called a parameterised ReLU. The disadvantage is that the negative gradient is never 0, and it takes time to find the correct alpha
- ELU max (x, a*(e^x - 1)) uses exponential decay when the function output is negative. Here also, the alpha has to be tuned well, and it is computationally expensive
- GeLU, as defined below, is used for SOTA deep NN models now. It has been empirically proven to work  best on enterprise models. The downside is that it is more computationally expensive
- <img width="644" height="326" alt="image" src="https://github.com/user-attachments/assets/ac1986a5-58cb-4eb6-aa7e-9d59623a7e79" />
- Tanh and sigmoid functions should not be used, as the gradient becomes 0 on both the negative and positive sides
- The practical view is to start with ReLU and modify with Leaky ReLU, and only use GeLU for training SOTA models

# Day 92 - 18/06/2026
## Non-linearity
- Linear models cannot classify an XOR function
- If both black and white are classified as 1, then since grey is in between, it also needs to be classified as 1
- Relu (max(x,0)) birngs the required noon linearity
- With this ReLU in the mix, two functions classifying white and black separately can be added together with ReLU
- Generally, these nonlinear functions do not have their own parameters and work on the linear parameters that they surround
- Layers are generally defined as the number of sequential components ( ReLU or parallel layers are not calculated) in a neural network. By architecture, they are the largest computational unit that remains unchanged throughout different architectures.
- The universal approximation theorem guarantees that a linear -> ReLU -> Linear model can approximate any arbitrary continuous function. In practice, it is very difficult to train this model

# Day 91 - 17/06/2026
## Linear, Binary, and Multiclass Classification in PyTorch
- Generally, the shape of train images is 4 dimensions - batch size, number of channels, image width, image height
- `torch.stack` can be used to stack all the images in the dataset, and `torch.tensor` can be used to stack all the corresponding labels
- Then we can define the model, which can be a linear model with nn.Linear(128*128*3, 1) and define the loss as MSELoss
- We can then define the optimiser as MSE loss for linear, binary cross-entropy for binary logistic, and cross-entropy for multiclass classification. The inputs are primarily the model parameters and the learning rate
- Then we run epochs and predict the label using the model, then define the loss function, set the optimizer to zero grad, run backwards, and then take a step for the  optimizer.
- We might need to play around with the learning rate to ensure that the model does not explode
- Finally, the accuracy of the model is tested on the test set.
- For multiclass classification, the number of outputs is set to be the number of classifiable classes, like nn.Linear(128*128*3, 6)
- Prediction of multiclass classification is always done using argmax over the softmax probabilities.

# Day 90 - 16/06/2026
## Computational Graphs
- Gradients for regular functions quickly get complicated as there are differentiations of many matrix operations
- Computational graphs help to create a simpler workflow for gradient calculation
- The forward pass is to create the computational graph
- <img width="1143" height="53" alt="image" src="https://github.com/user-attachments/assets/b59bf696-b10a-42cd-8181-97577141768b" />
- The backward pass is to calculate gradients from end to beginning
- <img width="1216" height="607" alt="image" src="https://github.com/user-attachments/assets/3d4d4fab-542c-49e4-a421-a53d0b1ab9da" />
- This is done so that the index function at the end, which is a vector, always makes it a vector and Jacobian (of individual functions) multiplication, thereby reducing the number of overall computational parameters
- The backpropagation can be done only once, and one backpropagation computes the gradient for all the parameters. Since it collapses all parameters while calculating the final gradients, the active parameters drastically reduce during backpropagation
- In PyTorch, a `function.backward()` calculates gradient for all parameters where requires_grad is set to true.
- The first gradient is always a vector in PyTorch
- Setting `requires_grad` to true ensures that the computation graph is built and the gradient is calculated when backwards is called.
- In each epoch, the `zero_grad` needs to be set so that gradients are not stacked upon each other.

# Day 89 - 15/06/2026
## Optimization
- The loss function is calculated over the entire dataset
- The idea is to minimize loss so that we can find optimized parameters
- Gradient Descent is an iterative method of updating the parameters with a negative gradient
- The initialization is randomly done, generally using a Gaussian or a uniform distribution
- Local minima are generally not a problem for deep learning algorithms, but large learning rates can create a problem
- The challenge is to compute complex negative gradients efficiently

# Day 88 - 14/06/2026
## Loss Function using Tensors
- Loss for a linear model can be calculated by mse_loss. It's defined in the functional module
- <img width="532" height="35" alt="image" src="https://github.com/user-attachments/assets/f4bc80c2-e3a5-44f6-8193-b6e2fcaea86d" />
- Loss for binary classification can be calculated from binary cross-entropy loss with logits. This is also defined in the functional module
-<img width="925" height="179" alt="image" src="https://github.com/user-attachments/assets/9b3d366b-1e62-41af-b4ee-21852213253d" />
- Loss for multi-class classifications needs to be done using cross-entropy loss. This is also defined in the functional module
- <img width="740" height="212" alt="image" src="https://github.com/user-attachments/assets/e20f6f5b-7dde-4fea-a822-9d3ecff64fb3" />
- For cross-entropy losses (binary or categorical), never put a sigmoid or softmax function in the loss definition. Sigmoid or softmax is already integrated with the loss function. Hence, only the linear model needs to be provided to the loss functions.
- Doing otherwise might result in 0 on infinite within a log, which might crash the training pipeline

# Day 87 - 13/06/2026
## Loss Function
- Loss function has two parameters, theta, which are the model parameters, and the dataset on which the model is to be trained
- Linear regression model works on L1, L2, or MSE losses
- Binary classification works with binary cross-entropy loss and the sigmoid function
- Multiclass classification works on categorical cross-entropy loss and the softmax function
- Expected Loss is the mean or expectation of all losses
- The goal is to minimize the Loss function to find the optimal parameter using Gradient Descent

# Day 86 - 12/06/2026
## Linear regression
- Linear regression is a linear transformation from n inputs to d outputs
- It struggles to separate disjoint classes
- Linear binary classification can take the same linear transformation, run through a binary sigmoid function
- Multi-class classification can also be performed similarly by passing it through a softmax layer
- softmax preserves the order. Softmax maintains the relative ranking of the input values. If one score is larger than another before applying softmax, it will still be larger after applying softmax.
- You can skip the softmax computation during prediction/inference and just use argmax directly on the raw scores (logits)
- Never apply sigmoid and softmax within the neural network class definition
- Multi-class classification has always fixed classes where the output has to be a particular class. There are no negative examples, and classes are mutually exclusive
- Multiple binary classification (i.e., running multiple classes through sigmoid rather than softmax) can result in multiple categories and might require negative examples during training.
- It is used for multi-label tagging, such as in which locations is it going to rain tomorrow
  
# Day 85 - 11/06/2026
## Gradients
- Deep networks can be viewed as a gigantic nested function - f(x) = f1(f2(x))..
- When an n-dimensional input maps to a scalar output, the partial derivative is an n-sized row vector.
- When a scalar maps to an m-dimensional output, the partial derivative is an m-sized column vector
- When an n-dimensional input maps to an m-dimensional output, then the partial derivative is an m*n Jacobian
- Back propagation is essentially the chain rule computed in a specific way, where inner function derivatives are first calculated, followed by outer function derivatives

# Day 84 - 10/06/2026
## Tensors
- Data sets can increase in dimensions like vectors, matrices, images(with channel dimensions), videos (with time dimension)
- Tensors are the basic unit in PyTorch that represent these datasets as multidimensional arrays
- It has 3 basic properties - shape, ndim, and dtype
- Tensors provide an easy way to represent and manipulate data

# Day 83 - 09/06/2026
## Pre-trained Tokenization
- Tokenizers are rarely trained from scratch
- Tokenizers are sometimes specific to a model for which they are tokenizing
- These generally convert the subword lemmas into indexes for the entire vocab.
- A typical flow for a BERT tokenizer would look like this:
- <img width="885" height="417" alt="image" src="https://github.com/user-attachments/assets/0a25192a-460b-4677-b14d-621405bc7b1a" />


# Day 82 - 08/06/2026
## Tokenization
- Tokenization can be of 3 types: Word, subword, and character
- Character splitting makes keeping the context difficult if the order is not preserved
- Word splitting is good to preserve the semantic meaning, but it can explode if the vocab size is huge.
- A subword lemma is a better approach to reduce the vocabulary size
- To have a constant window, either padding or truncation is used.
- To distinguish between word tokens and special tokens, an attention mask is used.
- Bucketing is also used for smart context window management, where similar-length sequences are grouped together.
- Smart truncation preserves important parts of a long text instead of cutting it off randomly.

# Day 81 - 07/06/2026
## Torch vision visualization
- For images, there are primarily 2 types of visualization: bounding boxes and segmentation masks
- For bounding boxes, once the model predicts the object class, using this utility, the boxes can be drawn against the target class items
- For the segmentation mask, a similar process is followed, but here all pixel values for the entire object class are identified, and then that is used to overlay color on the images.

# Day 80 - 06/06/2026
## Transfer Learning
- To train deep neural networks, sometimes there is not enough data, and sometimes there are not enough resources.
- In that case, we can either freeze the hidden layers and train only the output layers (to change the number of output classes) or we can finetune the existing block of hidden layers to further increase accuracy.
- In torchvision, the last block can either be accessed via fc, or if it's the entire classification block, it is accessed via the index.
- <img width="1207" height="598" alt="image" src="https://github.com/user-attachments/assets/314531e6-f6d4-4040-8922-abe2e4108ce3" />

# Day 79 - 05/06/2026
## Statistics tidbits
- Probability mass function (discrete) has to always sum to 1, but probability density function (continuous) can sum to more than one. The reason is that for discrete events, there is always a probability assigned at a point, but the probability of a point for a continuous function is very close to 0.
- For discrete events, variance is finite, but for continuous events, the sum can be infinite.
- There are 3 types of distributions
  1. Data Generating - The real-world events that generate a distribution
  2. Empirical - The data that we measure in the real world
  3. Model - Based on the data collected, predict the data
- Sampling example includes any real-world event, such as hitting a key while typing or clicking a picture to take a snapshot in time.
- Samples are always Biased, while sampling is not. For example, if we repeat the process of a fair coin toss over and over again, the chance of getting exactly 50% for each experiment is 0
- Labelling data is the process of associating a meaning with the data

# Day 78 - 04/06/2026
## Torch vision models
- Many default models are available in PyTorch that are pretrained
- Various architectures like Google Net, ResNet 50, and so on
- Pretrained models need to be put in the eval model, and then input batches should be fed for prediction
- The prediction is in terms of logits, which is converted to probability with softmax
- then top_k is used to choose the top probabilistic classes.
- The output classes can be either fetched from a JSON mapping or from class metadata
- The class metadata can be used to load an empty model and then use the latest weights

# Day 77 - 03/06/2026
## Torch distribution
- We can define various distributions using the `torch.distribution` module
- These can include Bernoulli, normal, and so on.
- It is important to remember that even when we specify 1000s of samples, the value of the mean and variance (in case of normal distribution) will never be equal to the specified value. It will always have slight randomness

# Day 76 - 02/06/2026
## Torch vision dataset
- We can load a prebuilt dataset like CIFAR10, MNIST, and so on
- The Loading mechanism differs from dataset to dataset
- For custom data loading, the images need to be segregated into their own class folder.
- If a validation test set is provided, then it also needs to be segregated.
- <img width="802" height="302" alt="image" src="https://github.com/user-attachments/assets/b7065c0c-eae7-488c-a5e1-4c3c25c94385" />
- The Fake dataset creates a random dataset based on channels and pixel configurations

# Day 75 - 01/06/2026
## Torch vision modules - Transforms pipelines and Augmentation
- The compose method can be used to construct a custom pipeline.
- Image augmentation is necessary for creating additional sample data points.
- Random resized crop can randomly crop the image to a specified size
- Random Horizontal flip can flip the image based on a probability
- Color jitter can randomly increase brightness and contrast
- Custom classes (such as adding salt and pepper noise or adding Gaussian noise) can also be applied to the pipeline

# Day 74 - 31/05/2026
## Torch vision modules - Transforms
- ToTensor transforms a PIL image to a tensor
- <img width="697" height="333" alt="image" src="https://github.com/user-attachments/assets/22dcf932-b897-494a-954b-730742f2f598" />
- ToPILImage transforms an image back to a tensor
- <img width="753" height="189" alt="image" src="https://github.com/user-attachments/assets/f1d6c28d-7159-4884-b46a-c6f37cf877ff" />
- Resize scales down the original image to the resized image (2048*2048) to (50*50)
- <img width="567" height="168" alt="image" src="https://github.com/user-attachments/assets/fb9b3c52-fcf4-473c-87df-95626ac2e5b7" />
- Centercrop crops the center of the image to the desired pixel size.
- <img width="683" height="159" alt="image" src="https://github.com/user-attachments/assets/13a4907c-571a-4272-a856-89fdbe8c8e5a" />
- Transform normalizes an image to a 0 mean and unit standard deviation.
- The values for the mean and standard deviation are derived from values of a much larger dataset.
- <img width="573" height="71" alt="image" src="https://github.com/user-attachments/assets/b3dbf59a-d54e-4d49-bbb2-a1ccfa4bea61" />

# Day 73 - 30/05/2026
## Torch vision modules
- There are 4 main fundamental modules within Torch Vision. These include:
  1. Transforms - This contains predefined libraries for image processing (cropping/flipping/rotating/resizing, etc.)
  2. Utility function - These contain various functions such as decode_images to tensor, save_images, make_grid, etc.
  3. Datasets - These contain all predefined datasets commonly used for machine learning
  4. Models - Predefined architecture or pretrained models such as ResNet50

# Day 72 - 29/05/2026
## Optimizing Model efficiency
- Apart from accuracy (Or F1 scores), other constraints like model size and inference time also determine model applicability based on the situation
- To get the model size, we have to sum up all elements within all parameters and multiply by the parameter size
- <img width="917" height="443" alt="image" src="https://github.com/user-attachments/assets/d5fb9f97-0003-4b65-92c0-279e433abef1" />
- For evaluating inference time, we have to run multiple iterations for time evaluations and then take the average
- <img width="946" height="467" alt="image" src="https://github.com/user-attachments/assets/fc9fb989-d18c-48bc-9a74-253319ed6945" />
- The model can then be selected based on either the constraints or on a weighted-based approach.
- For a weighted-based approach, the metrics first need to be normalized, and then the weights should be calculated
- <img width="1126" height="443" alt="image" src="https://github.com/user-attachments/assets/425fff69-47d3-4db1-b09f-44dbaacedd13" />

# Day 71 - 28/05/2026
## Hyperparameter optimisation with Optuna
- It is very difficult to search for the best combination of hyperparameters iteratively, as that is time-consuming
- Random searches are faster but might not give an optimal solution.
- The best approach is to follow a tree-based search to find the optimal hyperparameter set, which Optuna does
- First, we have to define the search space with a combination of ranges for the hyperparameter search
- <img width="895" height="271" alt="image" src="https://github.com/user-attachments/assets/aa8f0e5b-251c-48bd-be5f-6b605cac3d5f" />
- Then we have to create and run the study
- <img width="909" height="206" alt="image" src="https://github.com/user-attachments/assets/f780dea0-575b-4e37-a07f-2774079dcd4c" />
- Finally, we will have to get the best parameter set
- <img width="563" height="387" alt="image" src="https://github.com/user-attachments/assets/e9ec42b6-0590-4f22-87a6-2090a3f0fed9" />
- Optuna also provides various visualisations which help to understand the best hyperparameter combination.

# Day 70 - 27/05/2026
## Flexible architecture
- A Flexible CNN architecture comprises several components
- <img width="1020" height="481" alt="image" src="https://github.com/user-attachments/assets/5eacb1e2-328d-4a79-a4a5-472b83d8a577" />
1. The number of layers, the number of filters, and the size of the kernel can be dynamically tuned
   <img width="786" height="410" alt="image" src="https://github.com/user-attachments/assets/f0a34ba6-22e2-489f-8494-5d100a9fe693" />
2. Since we do not know the flattened size for the first fully connected layer, we have to determine that in the first pass of the feed-forward method.
   <img width="726" height="350" alt="image" src="https://github.com/user-attachments/assets/cc07b497-0f4d-4e3c-a627-2173927d2cc1" />
3. The dropout rate can be assigned dynamically as a hyperparameter
   <img width="806" height="330" alt="image" src="https://github.com/user-attachments/assets/3a549f47-8942-4e33-8fd8-1d87946b71d7" />
4. The number of nodes in the fully connected layer (denoted by fc_size) is also a hyperparameter

# Day 69 - 26/05/2026
## Hyperparameter tuning
- Architectural
  1. Number of Layers
  2. Number of neurons per layer (including filters, paddings for CNNs)
  3. Activation functions (Relu/Softmax, etc.)
- Training
  1. Learning rate + scheduler (see below)
  2. Optimiser (Gradient Descent/RMS prop/ Adaptive momentum - ADAM, etc.)
  3. Batch Size - A larger batch size means faster learning but requires more memory and runs the risk of overshooting the minima, whereas a smaller batch size is slower but memory efficient and finds the minima
- Regularization
  1. By weight decay (L2 regularisation)
     <img width="1247" height="121" alt="image" src="https://github.com/user-attachments/assets/d4f97671-fc42-4645-8e2b-2cd8bd8c6520" />
  2. By dropouts
     <img width="557" height="58" alt="image" src="https://github.com/user-attachments/assets/a3b2b98c-9397-4852-a5bb-f7b2e67044e1" />
  4. By early stopping
  5. by batch normalisation
     <img width="925" height="65" alt="image" src="https://github.com/user-attachments/assets/0ccc3259-6ea9-43b9-b7e9-4d5a293fbe0c" />

# Day 68 - 25/05/2026
## Learning rate scheduler
- Learning rate schedulers are used to dynamically adjust the learning rate.
- It's done so that the model learns faster during initial epochs and then gradually updates in smaller iterations to improve accuracy and reach global minima
- There are 3 types of LR schedulers available in PyTorch
- Step LR reduces the LR in a fixed epoch interval by a fixed amount
- <img width="1579" height="243" alt="image" src="https://github.com/user-attachments/assets/e37aeca3-c56b-4c5c-bf1a-4d58241e25b8" />
- Reduce LR on Plateau dynamically decides when to reduce the learning rate if the epochs do not improve accuracy
- The monitoring in this case is done on a metric like validation accuracy
- <img width="1520" height="279" alt="image" src="https://github.com/user-attachments/assets/56282046-d02e-4d16-88b6-522ab1c40850" />
- Cosine Annealing LR reduces the learning rate smoothly following a cosine curve, with the number of epochs and the minimum learning rate being the hyperparameters
- <img width="1369" height="269" alt="image" src="https://github.com/user-attachments/assets/c2dbf9da-07f1-424f-bd5c-be90d9f8cc2c" />

# Day 67 - 24/05/2026
## Optimization
- Optimisation in ML means either maximising or minimising hyperparameters
- Maximising hyperparameters includes precision, recall, accuracy, and F1 score
- Minimising hyperparameters includes log loss, mean-squared errors, training time, etc.
- Models can be externally improved by improving the quality of the sample dataset, with more data, and having better feature representation
- Models can be internally improved by tweaking the number of layers, dropouts, and batch sizes

# Day 66 - 23/05/2026
## Evaluation Metrics
- Accuracy is not a good ML metric when there is an imbalanced data set
- Precision measures cases where false positives have more impact (falsely detecting disease and then performing expensive treatment.
- Its formula = `TP/(TP + FP)`
- Recall measures the impact of false negative cases (not being able to detect cancer when he has cancer might mean that the patient might die)
- Its formula is = `TP/(TP+FN)`
- A better metric is the F1 score =`2* ((Precesion*Recall)/(Precision+Recall))`

# Day 65 - 22/05/2026
## Model inspecting and debugging
- Basic model parameters can be just printed using print(model)
- <img width="1008" height="389" alt="image" src="https://github.com/user-attachments/assets/a3f8b84e-6082-40eb-a799-c814baf6fb6a" />
- model.param.shape prints the parameters of each layer
- <img width="388" height="345" alt="image" src="https://github.com/user-attachments/assets/fe8f4d11-181e-4cc5-8434-1c3fef322305" />
- numel provides the total parameter list
- <img width="828" height="270" alt="image" src="https://github.com/user-attachments/assets/a7e49772-75d9-43c3-90b1-fd7717f8bbd4" />
- named parameter provides the name and parameter shape for that layer
- <img width="524" height="382" alt="image" src="https://github.com/user-attachments/assets/dc9b1d1e-0fab-4c9d-97d2-1349b3aad65c" />
- named children provides just the first-level children, whereas module provides the entire hierarchy
- <img width="995" height="215" alt="image" src="https://github.com/user-attachments/assets/e21feb93-6b88-445c-a583-72890fa81886" />

# Day 64 - 21/05/2026
## Modularisation and refactoring
- The ideal scenario, both the approaches (nn.module and nn.sequential) together
- Instead of repeating the same blocks over and over again in the forward method, group them in a sequential module and then just use those blocks in the forward method
- Instead of defining the convolution, relu, and maxpool block, we can define a class encompassing these 3 modules and then define only the class in the init module.
- <img width="922" height="294" alt="image" src="https://github.com/user-attachments/assets/1a49d5e3-0236-4200-8f07-72147760c023" />

# Day 63 - 20/05/2026
## CNN continued
- In the Sequential module, the computation graph is static, thereby not allowing the use of loops, ifs, etc.
- The tradeoff to this is that the sequential neural networks are faster.
- Use nn.module, instead of nn.sequential

# Day 62 - 19/05/2026
## CNN continued
- Generally, classification models have multiple convolutional layers.
- In the fully connected layer, we add a dropout layer so that the model cannot overfit. Randomly, it is set to 20% - 50% (percentage might vary) deactivation
- Weight decay is added to the optimiser to avoid overfitting. They do it by adding a penalty to Large weights for any neuron-to-neuron connection, thereby smoothening the curve
- <img width="1189" height="575" alt="Screenshot 2026-05-21 at 12 09 18 AM" src="https://github.com/user-attachments/assets/05c1e7fc-d902-4604-94d0-42a8d1c1350d" />

# Day 61 - 18/05/2026
## CNN continued
- The init method for a CNN comprises a conv2d layer, followed by RELU, and then by a maxPool2D layer
- The MaxPool2D layer extracts the most important pixel information by applying a filter
- The dimension of the fully connected layer at the end is the number of channels, followed by the reduced dimension of the original pixels because of max pooling
- <img width="944" height="415" alt="image" src="https://github.com/user-attachments/assets/1404ac08-6215-4799-88b6-075e32ba23b9" />

# Day 60 - 17/05/2026
## CNN continued
- In Pytorch, Conv NN is defined by the nn.conv2d module.
- It takes a few inputs
  1. in_channels, which is generally 3 based on RGB
  2. out_channels defines how many filters we want the CNN to use
  3. kernel_size defines the size of the filter matrix. A size of 3 means it's a 3*3 matrix filter, and can focus on the pixel and each of its 8 surrounding neighbouring pixels
  4. Stride defines how the sliding window of the filter moves; a size of 1 means the filter is applied to each pixel
  5. Padding is applied so that the sliding window for filters can scan the corner pixels as well. For example, a kernel size of 5 will mean the padding has to be 2. Gor kernel size of 3, padding is 1.
  - <img width="1808" height="717" alt="image" src="https://github.com/user-attachments/assets/5bc38545-6d38-406b-80f2-a87fc4d4bbdf" />

# Day 59 - 16/05/2026
## CNN
- From individual pixels, it's hard to recognize any patterns.
- Filters in CNN help in identifying patterns in the image.
- These filters are auto-detected by CNNs based on the sample images

# Day 58 - 15/05/2026
## Pipeline Debugging
- To make the transform pipeline more robust, Images can be augmented to enhance training
- Augmentation can be flipping the image, rotating the image, or changing the color/condition of the image.
- The only thing is to ensure that this is not overdone, as then the model will be trained on junk data
- Catching errors and keeping track of them is another important part of a robust pipeline
- Error tracking can be for image corruption, image size, image color, etc.
- Monitoring the errors can help in identifying shuffling bugs (where all the images are not getting loaded because of buggy shuffling), Latency issues, and data imbalance ( 1/ set of images being loaded multiple times)


# Day 57 - 14/05/2026
## Data Loader
- After creating the dataset and the transform pipeline, dataloaders are used to serve the data in batches for training and validation
- First, the train test validation split has to be created, and it is done using a PyTorch module called random_split
- After this, the data loaders are used for loading the data in various batch sizes.
- Generally, a small batch size of 32 epochs is preferred to avoid CUDA/MPS memory failure issues
- If there are 10 batches required to load the entire data set once, and then there are 10 epochs (one pass of the full dataset), then in total there are 100 batches
- The data loader completes the entire epoch. That means if the batch size is 32 and at last there are 4 samples left, the last batch will be of size 4
- For train dataloaders, shuffle = true needs to be mandatorily set. For training and validation, it's optional as the model is then in an eval mode.
- Loading of data should always be done in __init__ and never in __getitem__
- <img width="981" height="600" alt="Screenshot 2026-05-15 at 12 42 25 AM" src="https://github.com/user-attachments/assets/8cdeb422-f9c6-4546-88c3-d276e9099362" />

# Day 56 - 13/05/2026
## Transform Pipelines
- After the data set class is created, we need a transformation pipeline to properly format the data
- The transforms module for image data formatting has various steps
- It starts with the resize component, which resizes the image to the desired pixel value on the shorter side
- Crop center will then just get the center of the image, thereby creating a square image
- To Tensor will transform the image to a Tensor
- Normalize will scale the tensors between 0 and 1 and then center the value using mean and standard deviation
- Ultimately, it can be added to the Dataset's __init__ method as self.transform and then used in the __getitem__ method to return the transformed image.
- <img width="1097" height="346" alt="Screenshot 2026-05-15 at 12 02 17 AM" src="https://github.com/user-attachments/assets/a48e5547-a7e4-4f6a-93c3-0ba29479299c" />

# Day 55 - 12/05/2026
## How to build a custom dataset in Pytorch
- Custom dataset classes inherit the Dataset superclass
- It mandatorily has to implement 3 dunder methods: __init__, __len__, __getitem__
- __init__ is used for lazy initialization, so that data is loaded when necessary.
- This is just defined to provide the paths of where the data is available
- <img width="1004" height="296" alt="image" src="https://github.com/user-attachments/assets/171db8ee-ac79-4189-b56f-102cc55d6dab" />
- __len__ method just gets the length of all data samples in the dataset
- <img width="1001" height="178" alt="image" src="https://github.com/user-attachments/assets/f201d0c0-fdb5-409f-ab6c-5b15e3599305" />
- __getitem__ gets a specific data sample based on the index and returns it with the corresponding label
- <img width="1015" height="443" alt="image" src="https://github.com/user-attachments/assets/86c3c893-e6d7-49f6-8618-4282326c6a1b" />

# Day 54 - 11/05/2026
## MNIST classification using PyTorch part 2
- Next, check the device to make sure the GPU is available
- Initialize the model and move it to the device. Both the model and the data need to reside on the device
- Define the loss, cross entropy, and optimizer as Adam
- Run training loops for around 10 epochs, where you put the model in the training mode, load the data on the device, clear any gradients, get the output from the data, calculate the loss, and apply the loss to the gradient
- You can calculate the progress and see how the loss is decreasing, and the accuracy is increasing.
-  Testing loop follows the same cycle with the test data, just the model is now set to eval, the loops are run with torch.no_grad and the accuracy is calculated on the unseen data.

# Day 53 - 10/05/2026
## MNIST classification using PyTorch part 1
- For vision models, PyTorch used the torchvision module
- Transforms from torchvision module is used to convert digits to tensors and normalize them using a defined mean and variance.
- MNIST dataset loading is done using the torchvision module
- Data is loaded with dataloader. The train set has shuffle set to true, but the test set is set to False.
- Below is how we can define the classifier class. Flatten is used to convert the channel and pixel values to a flat array
- <img width="516" height="427" alt="image" src="https://github.com/user-attachments/assets/8bcb7781-ee43-48c3-9be6-60b2cec990a1" />


# Day 52 - 09/05/2026
## Loading on Device
- PyTorch by default uses CPU unless a GPU is specified.
- The availability of CUDA or MPS can be tested with the code below
- ```python
  import torch
  print(torch.mps.is_available())
  ```
- Both the model weights and training data need to be shifted to the device
- The method `.to(device)` is not inplace. Therefore, it always needs to be assigned to a variable
- Batch size should be carefully considered so that we don't end up getting CUDA/MPS OOM errors.
- The entire revised workflow looks like this:
- <img width="910" height="393" alt="Screenshot 2026-05-10 at 11 29 54 PM" src="https://github.com/user-attachments/assets/cc38c346-a29f-4200-9128-a49f148a7eef" />

# Day 51 - 08/05/2026
## Optimizers and Gradients
- `loss.backwards()` calculate the gradients, which is how much each weight should change to have a minimal loss.
- Generally, SGD and Adam are used as optimizers
- Learning rate defines the step size
- The actual update is done by `optimizer.step()`.
- `optimizer.zero_grad()` clears all gradient calculations at the start of each epoch

# Day 50 - 07/05/2026
## Types of Loss
- MSE Loss used for linear regression models
- <img width="304" height="137" alt="image" src="https://github.com/user-attachments/assets/615527bb-9534-4add-ab5b-eb35b78ce3bf" />
- Cross-Entropy Loss is a soft loss for Logistic Regression models
- <img width="1014" height="327" alt="image" src="https://github.com/user-attachments/assets/cd1d7c9a-4f90-495d-bc1b-f1f3682d4f43" />
- MSE and cross-entropy loss should not be used interchangeably
- There are various types of loss functions as given below
- <img width="1005" height="319" alt="image" src="https://github.com/user-attachments/assets/f8e13e0c-ec65-4aac-8377-ccfa081e21b3" />

# Day 49 - 06/05/2026
## Model definition pipeline in PyTorch
- Rather than defining a neural network model using sequential, the better practice is to use a class that inherits nn.Module
- This class mandatorily defines 1 constructor and the forward method
- The constructor calls super to inherit the tracking mechanism from the superclass and defines the layers
- The forward method orchestrates the layers by combining them one after the other
- The forward method does not need to be called explicitly; PyTorch calls it automatically
- The training always follows a defined pattern of
  1. Looping over the data in epochs
  2. Setting the optimizer to zero grad.
  3. Forward pass by calling the model with the epoch data.
  4. Calculating the backward pass and backpropagation losses based on model output and the true label
  5. Applying the back propagation losses
  6. Taking the next step by calling optimizer.step()
- For evaluation, model.eval() is setfollowed by torch.no_grad(), so that no further gradient is calculated.
- Test data calculates the actual accuracy of the model
- If the model needs to be retrained, the model needs to be put into training mode by calling model.train()

# Day 48 - 05/05/2026
## Data Preprocessing in PyTorch
- Pytorch has a standard way to handle data
- If the data is numeric, generally, the data is first transformed into a tensor, and then it is normalized
- <img width="1011" height="335" alt="image" src="https://github.com/user-attachments/assets/0b9f1725-b538-49a9-9793-4f103237531e" />
- This is followed by the data load, where the transformation is applied
- <img width="1013" height="97" alt="image" src="https://github.com/user-attachments/assets/629cabdd-dd83-4abb-8c9f-7ad75a138097" />
- Finally, the data loader is used on the dataset to complete preprocessing
- <img width="1005" height="82" alt="image" src="https://github.com/user-attachments/assets/5008871b-4000-4684-a1e8-ce2dd6d05e4f" />
- The entire pipeline looks something like this
- <img width="1005" height="356" alt="image" src="https://github.com/user-attachments/assets/66cc941b-d37f-4098-b46e-c2d060a821c8" />

# Day 47 - 04/05/2026
## Math behind tensors
- Scalars are applied element-wise on a tensor. Hence, 2 * [[1],[2],[3]] becomes [[2],[4],[6]]
- This is done by broadcasting a scalar to match the dimension of the tensor.
- Broadcasting can also be applied to tensors where [[1],[2]] + [[2]] is automatically extended to [[1],[2]] + [[2],[2]] to give [[3],[4]]
- Broadcasting also works on multi-dimensional tensor shapes of (1,2) + (2,1), which is first converted into (2,2) + (2,2) by repeating the values and then adding them

# Day 46 - 03/05/2026
## System Design: Twitter
- Start with the client, Web, and mobile apps
- LoadBalancer: Keep it simple with round robin and the OSI layer 7, i.e., application
- Load balancer routes the traffic to API gateways, which are responsible for executing the functional requirements
- These services will primarily include
  1. TWEET CRUD service: Create, edit, and delete tweets, likes, and retweets, as well as store metadata. It should have a high throughput. For this, the primary database would be a NoSQL database, as it scales very fast, and there are no complex joins on tweets. Also, since tweets are more like a JSON structure, it is a good choice. The media should be stored in a blob storage and use a CDN for content delivery, and Redis should be used for read cache. We should add a rate limiter so that bots cannot flood the system.
  2. Reply, retweet CRUD: Similar to Tweet CRUD, just indexed by tweetID for a snappier reply
  3. Tweet Search: Reverse index on Tweet content, username, and hashtags. We can use Elastic Search as it has the capability of full-text search. Change Data Capture (CDC) will be used to update the Elastic Search index.
  4. Timeline Service: We can use Fanout on the write strategy, as when every tweet is written, it will be put in a message queue. The MQ will then call the consumer worker, who will create the timeline cache for each follower of that tweet. For hot content (celebrity tweet), we will need to have a hybrid approach with Fanout on the read approach, where the content is only pulled when the user logs in.
  5. Profile Service: User creation and deletion will be a SQL DB as the data is structured. For followers structuring, an agraph DB makes more sense, as it allows accurate relationships to be established.
  6. Auth and Security: Authentication and authorization, data encryption via HTTPS, rate limiting for DDOS attack by limiting IP address-related requests and input validation both on client and server.
  7. Monitoring:- Healthchecks via Prometheus and Grafana. ELK (Elastic search log stash in Kibana). Alert manager/ pager duty with Grafana
  8. Load testing, automated testing with GHA pipelines, and backup and recovery.

# Day 45 - 02/05/2026
## Tensor
- Tensor.shape returns the tensor size. For example, a tensor.size(6,1) means there are 6 samples(rows) and 1 feature(column)
- When building neural networks, such as ```model = nn.linear(1,3)```, passing the above tensor works because by default the 1st dimension of any tensor is expected to be the number of samples
- PyTorch itself infers data types; however, the explicit dtype can be set using the dtype parameter.
- PyTorch handles type promotion while mixing dtypes automatically
- Tensors can be created from lists and numpy arrays. numpy and tensor share memory space, so changing one changes the other as well.
- torch.zeros, torch.ones, torch.rand works similarly to numpy.
- To convert a scalar to a tensor to add a dimension (there should be a minimum of 2 dimensions), the unsqueeze method can be used
- Squeeze does the opposite, it reduces the dimension, when the dimension is 1
- Slicing works in a similar way as it does in Python.
- To convert tensors to Python, the item method can be used. It can work only on a tensor with exactly 1 element
 
# Day 44 - 01/05/2026
## Activation Function
- A linear function cannot model complex curved data patterns
- Even after adding multiple neurons, it will still be a linear combination and cannot mimic nonlinear patterns
- Activation functions help here as they convert a linear combination of each weight and bias to a nonlinear function
- ReLU (Rectified Linear Unit) is the most common activation function, which is max(0, linear function).
- Sigmoid, Leaky Relu, Tanh, etc., are common alternatives
- Below is the way PyTorch implements this
- <img width="921" height="441" alt="image" src="https://github.com/user-attachments/assets/3ef7647a-e51e-4dfd-9666-cd16a06aa570" />
- This is similar to the way RBF kernels work. RBF works on the similarity of Gaussian functions to approximate the curve, the activation function does it by turning a linear function into a non-linear function, and then combines the outputs of each neuron to approximate a complex curve.
- <img width="1097" height="630" alt="image" src="https://github.com/user-attachments/assets/06d337a2-23ce-4686-820f-cdbbf95ec5c7" />

# Day 43 - 30/04/2026
## Building a Neural network with pytorch
- 3 essential components that have to be imported - torch for core functionality, torch.nn for building a neural network, and torch.optim for importing various optimizers
- To create features that an NN can consume in PyTorch, they are converted to tensors
- Each tensor consists of a batch (outer bracket) and each batch consists of samples (inner bracket)
- <img width="830" height="162" alt="image" src="https://github.com/user-attachments/assets/25c01e8c-369d-4998-aa16-83102e35757e" />
- Then the model is defined, and here the number of input and output nodes is also provided
- <img width="451" height="71" alt="image" src="https://github.com/user-attachments/assets/3daffde8-4ba1-49ff-9e57-a2fa657d9366" />
- Then the loss function and optimizer are defined
- <img width="578" height="81" alt="image" src="https://github.com/user-attachments/assets/f518dd00-4283-4ff7-97ad-2c346b62bc8a" />
- The entire training is done in a loop with multiple epochs
- <img width="609" height="301" alt="image" src="https://github.com/user-attachments/assets/5e0fb109-3e2b-46fa-9ca6-f6a847afd203" />
- An epoch is an entire pass of the given data once. Like this, multiple passes of the same data constitute multiple epochs
- Finally, the trained model is used for inference. The no grad specifies that the model is being used for inference and no longer for training.
- <img width="1009" height="133" alt="image" src="https://github.com/user-attachments/assets/3055562c-ced8-400d-875d-2f192c5ea86a" />

# Day 42 - 29/04/2026
## Message Queues
- A message queue is a link between a producer and a consumer. This temporarily holds messages/instructions that the producer sends and forgets, and consumers pull and process at their own pace.
- Analogy is where waiters place the order on the rails for the chefs to pick up. Queues are only necessary when the process is not synchronous.
- Properties of an MQ
  1. It has to send an acknowledgement that it has processed a message. Until the ack is sent, the message sits in the queue, so that in the event of failure, the message can be processed by another worker.
  2. This creates another issue of how the other worker knows that a worker is working on the message in the first place. There are many ways to do it: by providing a timeout for ack, by making the message invisible until ack is received, by having each partition block one consumer, etc.
  3. There might be issues that, before sending an ack, the worker crashes, but the message has actually been processed. In that case, there are 3 ways to deal with it
     i. At least once - Default strategy. The message will be delivered at least once, but the logic has to ensure that the transaction is idempotent so that there is no duplicate charge
     ii. At most once - that means the message will be deleted immediately after the consumption, so it might or might not be processed
     iii. Exactly once - this means that the message will definitely be delivered exactly one time. Extremely difficult to achieve in reality
- When to use a queue
  1. If the work is asynchronous
  2. If there is a burst of traffic
  3. If there is a mismatch between the load for the producer and the consumer
  4. And if reliability is required, so that the queue can hold the messages even if the consumer is down.
- How to handle high message throughput
  1. Create queue partitions - This will ensure that all queues are getting loaded with messages
  2. Create/scale up more consumers - This ensures that as partitions increase, there are more consumers to consume those messages
  3. Consumers should not be more than the number of queue partitions, as more consumers will not have dedicated partitions to pull messages from
  4. The partition key should be chosen based on high cardinality so that messages can be distributed across partitions, and at the same time, this key should also ensure ordering, i.e., if a $100 bill is deposited and a $50 bill is withdrawn, then the transaction should be executed in that order.
- Challenges of a queue
  1. If the producers produce more than consumers can consume, they can either scale the consumers up dynamically using a hyperscaler or provide system down messages using backpressure, or at least provide an alert for someone to take action.
  2. Poison Message - If a message fails to process after multiple retries, then the message should be moved to a dead letter queue (exception queue) for an admin to later come and look at
  3. If the queue itself goes down, then the best thing to do is to use a replica queue(persisted on disk with a configurable retention window), as such, provided by Kafka
- Few examples of MQ - Kafka (the most used), Amazon SQS (simple and easy), RabbitMQ (sophisticated and complex processing)

# Day 41 - 28/04/2026
## Six stages of ML pipeline
<img width="975" height="314" alt="image" src="https://github.com/user-attachments/assets/cc5ec6ec-910c-40f1-8283-ba32628033f8" />
- Data Ingestion: Collecting data to be fed into the model. The data can be of any shape or form
- Data preparation: Preparing the data for the model training. This is the most time-consuming aspect of any ML pipeline and determines whether an ML experience is successful or not
- Model architecture: In this part, the best-fit model is determined based on the available data. Generally, EDA is performed in this stage. In the case of a neural network, factors such as the number of nodes, the number of hidden layers, etc., are decided
- Model training: Once the model architecture is decided, model training starts. Things like hyperparameters, training batches, number of epochs, optimizer, etc., are decided
- Model Evaluation: Once the model training is done, it is tested on unseen data to judge the model's accuracy. This is done with a cross-validation dataset or hold out data set
- Model deployment. Once the model is evaluated to be of a certain Threshold accuracy, the model is deployed as a production pipeline.

# Day 40 - 27/04/2026
## Sharding strategy
- Sharding is the strategy to partition the database into multiple groups to increase scalability
- Sharding can be done based on a shard key. Good strategy for choosing the key is below
- <img width="581" height="330" alt="image" src="https://github.com/user-attachments/assets/fb6ba2b6-efd4-47a4-8e97-642e20fa0aba" />
- Here, cardinality means keys that can split the data into many groups. A contrary example includes any Boolean flag, as it will only split in 2 groups
- Data distribution strategy
  1. Range-based sharding - Divides the shard into a fixed range. Downside includes recency, i.e., all new user activities will hit the latest shard, and other shards will not be utilized that much
  2. Hash-based with consistent hashing:- the partition key is hashed based on the number of shards. Very easy to add a new shard with a consistent Has-ing technique. Put Hashes in a cycle. Default sharding technique.
  3. Directory-based sharding:- Uses a directory to map the shard. Good for Celebrity shards, but includes one extra hop, decreasing performance
- Challenges
  1. Celebrity Shards/Hotspots: One shard is hot for a particular reason: Can be handled either by directory sharding or by a compound shard key
  2. Cross-Shard operation: A query hitting multiple shards. Can be mitigated to an extent by adding a cache or by duplicating frequently used data across shards (The second approach is bad as this introduces a writing operation)
  3. Consistency:- Atomic operation might be a challenge as an operation across multiple shards. This can be mitigated by attaching a compensating operation (saga pattern) to the first transaction. So if the second transaction fails, the first transaction is undone.
  - 140 TB, 50K writes per second, etc., needs to be sharded
  - Below are the cases when sharding is necessary
  - <img width="567" height="338" alt="image" src="https://github.com/user-attachments/assets/134f5b43-44a6-4d48-b458-f530c7e57cd1" />


# Day 39 - 26/04/2026
## Caching strategy
- Caching is a strategy to store the most frequently accessed data in a place that can be served the quickest.
- There are 4 places that a cache can be placed
  1. **External Caching** - The Cache in this case is stored outside the server as a dedicated server like Redis. It suffers from network hops, but if there are multiple application servers, all can get help from having a single cache
  2. **In-Process / Internal Caching** - This Caching strategy utilises the app server's own memory to store the cache. This is the fastest, but if there are multiple servers, each server would need to store its own copy of the same cache.
  3. **Content Delivery Network** - This is mostly used for files, images, and video when they have to be distributed across the world. This provides low latency.
  4. **Client-side caching** - In the form of browser cookies and app memory, to deliver similar information quickly
- There are 4 types of **cache Architectures**:
  1. **Cache aside** - Most common and most used, in this strategy, the application server first searches the data in the cache, and if there is a cache miss goes and searches the data in the DB and stores a copy in the cache
  2. **Write through Caching** - The logic is to first write to the DB and then sync with the database. Extremely hard to do this in practice for distributed databases.
  3. **Write Behind Caching** - In this case, the write is to the cache and the read is from the same cache, while the database is updated in batches asynchronously. This strategy risks data loss if the cache server crashes.
  4. **Read through caching** - In this case, if there is a cache miss, then the cache server itself fetches the data from the DB without going back to the app server. The downside is that there needs to be special logic implemented at the Cache server to be able to implement this strategy
- There are 4 types of Cache eviction policies:
  1. **Least recently used** - Generally, the default
  2. **Least frequently used** - prioritises frequency of access over recency. Useful in scenarios where access patterns are highly skewed
  3. **FIFO** - Simple and the most ineffective
  4. **Time to live** - Great for data that can go stale, like API responses
- Common Caching Issues:
  1. **Cache stampede** - If a very high-frequency cache item is out of cache because of TTL, thousands of transactions can hit the DB at the same time, causing the DB to crash. Mitigated by either implementing a first transaction fetch cache, rest wait policy, or refreshing the high-frequency cache item proactively before its TTL expires
  2. **Cache consistency** - Since writes are to the DB and reads are from the cache, the users can read the old cache even though new information (like profile picture) has been updated in the DB. This can be mitigated either by waiting out the TTL or by implementing an invalidate cache on write policy, whereby a new cache has to be read when there is a corresponding write.
  3. **Hot Keys** - If a particular cache item is used many times more times than other items, then it can cause failure due to load. This can be mitigated by sharding that item to multiple cache nodes or by implementing the internal caching mechanism in each app server.
- What are the uses ofses of caching
  1. **Read heavy workloads**
  2. **Expensive queries**
  3. **High CPU utilisation of the database**
  4. **Low latency requirements**.

# Day 38 - 25/04/2026
## Single Neuron
- A single Neuron is initialised randomly.
- Then, its weight and bias terms are adjusted based on the activation function
- If the number of features increases, then the weight matrix also keeps on increasing.
- Finally, based on differentiation, the weights and bias are adjusted.
- <img width="1893" height="800" alt="image" src="https://github.com/user-attachments/assets/e4e17007-8212-478d-b1a8-a0e22b21a23d" />
- <img width="1782" height="876" alt="image" src="https://github.com/user-attachments/assets/c886aa0d-b67d-43ca-9988-5d84fdf8553d" />

# Day 37 - 24/04/2026
## Pytorch utility
- Before PyTorch, a simple addition of 2 numbers required 5 lines of code
- This is because early frameworks depended on a static computation graph that compiled the code before runs, resulting in it being static and not changeable during runtime
- This structure also made it impossible to debug the code line by line, and errors were cryptic rather than pointing to a specific code problem
- Pytorch solved all of these issues.

# Day 36 - 23/04/2026
## Mixture of Experts
- An agent is a control flow operator that repeats in a loop until the condition for the loop is met.
- It has an LLM that is guided by the prompt, keeps track of the user conversation and decides on what action to take based on the available tools
- There is a switch that performs an action and a memory that is shared by the LLM and all tools
- Below are the pros and cons of a single-agent system
- <img width="999" height="488" alt="image" src="https://github.com/user-attachments/assets/f2d79635-96ff-4ee0-99b2-8f78c1531210" />


# Day 35 - 22/04/2026
## Mixture of Experts
- A mixture of experts model is when you have multiple blocks of feedforward layers, and only some of them are activated at a time
- In the input block of a transformer, there is an attention block and a feedforward block that any token has to pass through for next word prediction
- In the case of MoE, these feedforward blocks are duplicated for various kinds of next-word prediction.
- To choose experts, a router will be activated.
- When a new token comes, the router maps the top k feedforward blocks and ignores the rest.
- That way, only a few billion parameters from the expert are activated at any time.
- <img width="620" height="537" alt="Screenshot 2026-04-22 at 11 53 36 PM" src="https://github.com/user-attachments/assets/cded58aa-e0f9-4490-a3a8-b07b623b95d2" />


# Day 34 - 21/04/2026
## Relational tables vs a knowledge graph
- Relational tables are great for storing structured data, but fall short when there are questions connecting back to the same entity via a relationship
- <img width="1252" height="620" alt="Screenshot 2026-04-21 at 11 45 09 PM" src="https://github.com/user-attachments/assets/b574b96f-23fe-4d02-8a93-6565afaf7a2b" />
- Knowledge graphs are a much nicer way to represent such a messy situation
- <img width="1247" height="610" alt="Screenshot 2026-04-21 at 11 47 00 PM" src="https://github.com/user-attachments/assets/605b5dda-0f08-4400-bd6b-4e26c05eb796" />
- The query Language of a knowledge graph is called Cypher
- Since it's very close to natural language, it's easy for LLMs to understand.
- Knowledge graphs are good for both structured and unstructured data.

# Day 33 - 20/04/2026
## Bayes theorem for posterior distribution
- While MLE is good for estimating Parameters based on a given data, it does not incorporate any prior belief
- Bayes Theorem provides a posterior distribution where theta is the variable given the distribution D
- It is given by <img width="753" height="125" alt="image" src="https://github.com/user-attachments/assets/557d6292-3080-4717-a16f-8b6c04fdd392" />
- Often, the denominator is not considered as it is not dependent on theta, and hence it is proportionally computed against the Likelihood and the prior
- Prior and likelihood both can be jointly estimated to get parameters such as mu and sigma for the normal distribution.


# Day 32 - 19/04/2026
## Maximum Likelihood Estimate
- MLE is a way to estimate an unknown parameter based on observed data points.
- The precondition is that we should know what kind of distribution we are drawing the data from.
- Based on the assumption that the samples in the distribution are identically and independently drawn, the MLE takes the form of a product of probabilities of the individual data points.
- Then the job is to maximise the parameter that we are interested in (In a head-tail problem, the parameter is the probability of getting heads, in a Gaussian distribution, it is the mean and variance)
- Maximising the likelihood is the same as maximising the log likelihood, as log is a monotonically increasing function. This is done so that handling the sum of items is easier than handling the product of items.
- The final step is to take the derivative of the log likelihood function and set it to 0 to get the maximum point.

# Day 31 - 18/04/2026
## Monitoring Agents in Production
- In production, the system might need to scale up to a multi-agent system. This means all agentic interaction needs to be tracked.
- The agents in production might need to subsequently scale to multi-modality, thereby requiring new methods for monitoring.
- In production, agents can improve based on the feedback, which is curated in real-time, making agent behaviour unpredictable.
- These changes might introduce new failure modes, higher complexity while calling new tools via MCP servers, or if the agentic patterns need to be changed
- The same evals that are used in Dev can be carried over to monitor system performance. Some new evals might be necessary based on production usage.
- Use  LLM-as-a-judge, code-based evals, and human annotation to judge system performance.
- These can be useful for CI/CD deployments as they can point out flaws related to a new enhancement (model change, code change, etc.)
- Maintain the golden dataset, augment it with new production scenarios and run the evals in the dev env before shipping changes to production
- An example of this
<img width="1884" height="879" alt="image" src="https://github.com/user-attachments/assets/a927123e-ca9b-416a-bc38-9e01ae8be592" />

# Day 30 - 17/04/2026
## Microsoft Agent Framework - Workflow
- The whole agent integration can be orchestrated by the workflow components of the agent framework.
- Executors and handlers are sort of langgraph nodes that carry out different tasks in a workflow. These themselves can house agents.
- Edges are what connect the executors to build the graph workflow
- Events are used for interactivity. They are used to pause and run the workflow, bring human-in-the-loop and provide observability.
- The power of MAF lies with its flexible workflow types.
- Sequential workflow is straightforward, executing one task after the other
- Parallel workflow is used to spawn multiple parallel threads, and finally, a collector/merger executor collects all of them
- Branching workflow is where, based on a switch case business rule logic, the workflow dynamically takes various paths
- There is a visualizer built-in that helps visualise the workflow graph in Mermaid. 

# Day 29 - 16/04/2026
## 8 Agentic Architecture Design Patterns
1. Agentic System Design - This covers workflow and orchestration. How agents will interact with Agents, tools, and the database
2. Tool Definition and Contract - This defines how the agent leverages all tools using protocols such as MCP
3. Data Design - All data sources from which data can be retrieved as context. Such as Vector DB/ Relational DB/ Graph DB
4. Prompt Library - Maintaining a Robust prompt library which can be finetuned as necessary.
5. Reliability Design - Incorporate logic to ensure that agentic design does not fail
6. Security and safety - Ensure that the guardrails are well-maintained
7. Evaluation and observability - Ensure that production systems have well-orchestrated evaluation loops and an observability platform to view them
8. End User Experience - A very well-orchestrated system can fail if it does not stand up to the user experience. Hence, UI-UX design is critical
<img width="341" height="621" alt="image" src="https://github.com/user-attachments/assets/cb71ca11-c101-45ab-9477-acdf2c2ed66f" />
<img width="355" height="604" alt="image" src="https://github.com/user-attachments/assets/a3336f91-b97b-481e-9b99-6f88bfffdc0c" />

# Day 28 - 15/04/2026
## Deep Neural Network
- It is another type of adaptive basis function
- While the kernel function calculates the similarity of one point with all the other points to provide a grand matrix k, the neural network provides another set of parameters that can linearly combine with features to provide a different state, which can then be used to finally predict y.
- The initial function that provides the inner linear transformation to a nonlinear function within the neurons is called an activation function
- Examples: ReLU, Leaky ReLU, sigmoid, Threshold functions
- Solving a neural network is a nonconvex optimisation problem
- Neural Networks can be solved using gradient descent
- Each Neuron can be thought of as a template to represent a particular feature when trained. Where the feature (digit recognition) will be maximised when the corresponding neuron is fired, as the similarity of the template to the features would be maximised.
- If there is a large number of neurons, then any linear prediction can be approximated.
- So each interval can be approximated with the activation function curve between that interval
- Since a neural network is a nested linear combination of activation functions, it can be represented as in the diagram below
- <img width="1159" height="800" alt="image" src="https://github.com/user-attachments/assets/0b80c04b-5108-4c02-a195-fe320e2750bc" />
<br><br>
- A deep neural network is nothing but a nesting of the activation functions, and finally getting the output with the final weights.
- <img width="1150" height="764" alt="image" src="https://github.com/user-attachments/assets/174d286d-c33a-4845-9efe-b28a50e3d760" />
- The weights are updated based on back propagation using the chain rule of differentiation.
- <img width="1221" height="734" alt="image" src="https://github.com/user-attachments/assets/69ecc55b-8cfb-4e9f-9507-9d076f71a147" />

# Day 27 - 14/04/2026
## Microsoft Agent framework contd..
- MAF has two types of memory, full thread and long-term.
- Full thread means all the chat interaction information is stored in memory
- Long-term means only key behavioural attributes from the overall chat are stored.
- It also has 4 types of middleware-
  1. Timing - Measures the overall time for agent interaction
  2. Security - blocks PHI/PII or other sensitive information
  3. Functional- Lists all the tool interactions
  4. Token counter -Keeps track of overall cost.

# Day 26 - 13/04/2026
## Microsoft Agent framework
- Microsoft agent framework brings the best of Symantic Kernel and Autogen
<img width="849" height="470" alt="image" src="https://github.com/user-attachments/assets/19512f11-8185-4895-b3f9-c5ea0a10d704" />
- We can define the connection details in the client and then define the agent with the client.
- This can then be defined as MCP clients, and all tools can be utilised.
- They can also be integrated with Microsoft AI Foundry, and the agents can be managed from the AI portal.

# Day 25 - 12/04/2026
## Cursor vs GitHub Copilot agent mode vs Claude code
- Choose Cursor if you want the strongest AI-first editor experience for interactive implementation, refactoring, and codebase-wide edits.
- Choose GitHub Copilot agent mode if you already live in GitHub and want agentic help without changing editors or team workflow too much.
- Choose Claude Code if you want a terminal-first agent that is editor-agnostic and more scriptable for advanced automation.

# Day 24 - 11/04/2026
## Evaluating the performance of LLM as a judge
- It is important to judge if the LLM judging the quality is actually good itself.
- There are 2 ways to do it
- 1. Code-based eval:- you submit the entire response that you want to evaluate and supply the ground truth in terms of true and false. Now check if the LLM judgement and ground truth match based on Code level eval
- 2. Cosine similarity-based eval:- If the ground truth is a sentence or two, then code-based eval would not work. In that case, we can use cosine similarity to judge the judgment accuracy
- Below is an example
- <img width="1209" height="552" alt="image" src="https://github.com/user-attachments/assets/989f5588-c8c4-49f6-bde7-042ca56f6067" />

# Day 23 - 10/04/2026
## Levenshtein distance
- Levenshtein distance is just a way to count the minimum number of single-character edits needed to change one word into another, where the allowed edits are insert, delete, and substitute.
- Levenshtein distance is sensitive to insertions, deletions, and substitutions at the character level, so it works well for typos, OCR noise, and small string variations such as bok vs book.
- Cosine similarity ignores character edit paths and instead compares vector direction, which is why it is commonly used for bag-of-words features, TF-IDF, and embeddings.
- A typical way to use both is a 20 80 ratio between cosine similarity and Levenshtein distance
```python
def hybrid_similarity(query, candidates, w_lev=0.4, w_cos=0.6):
    texts = [query] + candidates

    vectorizer = TfidfVectorizer()
    X = vectorizer.fit_transform(texts)

    query_vec = X[0]
    candidate_vecs = X[1:]

    cos_scores = cosine_similarity(query_vec, candidate_vecs).flatten()

    results = []
    for candidate, cos_score in zip(candidates, cos_scores):
        lev_score = normalized_levenshtein_similarity(query, candidate)
        hybrid_score = w_lev * lev_score + w_cos * cos_score

        results.append({
            "candidate": candidate,
            "levenshtein_similarity": round(lev_score, 4),
            "cosine_similarity": round(float(cos_score), 4),
            "hybrid_score": round(float(hybrid_score), 4)
        })

    return sorted(results, key=lambda x: x["hybrid_score"], reverse=True)
```


# Day 22 - 09/04/2026
## Evaluation-driven development
- It's a cycle of curating a dataset, tracking model changes, prompt tool, etc., as experiments, running evaluation for each experiment, and assigning an evaluation score.
- Curating a dataset comes down to evaluating a comprehensive dataset representative of the sample size, rather than exhaustive use cases
- Tracking changes include changing prompt tool router skills models etc.
- Evaluating experiments comes down to running code as eval or LLM-as-a-judge eval
- This includes learning from prod to be put in dev
- <img width="982" height="492" alt="image" src="https://github.com/user-attachments/assets/989de4d4-b537-46b5-96e5-14d8a9848bc9" />

# Day 21 - 08/04/2026
## Agent Experiment
- An experiment is a complete run of defining a dataset and evaluating the convergence metrics for an agent
- <img width="654" height="262" alt="image" src="https://github.com/user-attachments/assets/b9609105-f82c-467f-81b7-d569210fc12c" />
- The dataset can be uploaded as a dataframe, and then experiments can be run for evaluations
- Once the eval is done, the score looks like below
<img width="1687" height="364" alt="image" src="https://github.com/user-attachments/assets/9e04e3b5-2051-4e2b-9662-5936ff033512" />


# Day 20 - 07/04/2026
## Agent Trajectory and Convergence
- Agent trajectory is the path through router steps, tool call, and logic steps that the agent took for a given input
- As we have multiple tool-calls within an agent trajectory or we have a multi-agent system, the agent trajectory can become quite complicated.
- The agent trajectory matters because, through it, we can optimize agent steps and eliminate unnecessary tool calls.
- Convergence measures how closely the agents follow the optimal path for a given query
- This measures what percentage of time the agent is taking the optimal path given the same set of inputs
- Convergence score of 1 means 100% of the time, the optimal path is being chosen by the agent
- Convergence evals won't catch inefficiencies if an unnecessary step is taken by the agent every time.
- Convergence evals should always evaluate fully completed agent runs.
- Below is the convergence calculation
<img width="1908" height="904" alt="image" src="https://github.com/user-attachments/assets/44425ced-2595-4e20-a238-db091c4241a7" />



# Day 19 - 06/04/2026
## How to set up custom evals
- define the LLM as a judge (or custom) prompt template
- Query the required span
```python
query = SpanQuery().where(
    # Filter for the `LLM` span kind.
    # The filter condition is a string of valid Python boolean expressions.
    "span_kind == 'LLM'",
).select(
    question="input.value",
    tool_call="llm.tools"
)

# The Phoenix Client can take this query and return the dataframe.
tool_calls_df = px.Client().query_spans(query, 
                                        project_name=PROJECT_NAME, 
                                        timeout=None)
tool_calls_df = tool_calls_df.dropna(subset=["tool_call"])

tool_calls_df.head()
```
- Evaluate the tool call
```python
with suppress_tracing():
    tool_call_eval = llm_classify(
        dataframe = tool_calls_df,
        template = TOOL_CALLING_PROMPT_TEMPLATE.template[0].template.replace("{tool_definitions}", 
                                                                 json.dumps(tools).replace("{", '"').replace("}", '"')),
        rails = ['correct', 'incorrect'],
        model=OpenAIModel(model="gpt-4o"),
        provide_explanation=True
    )

tool_call_eval['score'] = tool_call_eval.apply(lambda x: 1 if x['label']=='correct' else 0, axis=1)

tool_call_eval.head()
```
- Upload into the observability platform
``` python
px.Client().log_evaluations(
    SpanEvaluations(eval_name="Tool Calling Eval", dataframe=tool_call_eval),
)
```

# Day 18 - 05/04/2026
## How is the Standard Kernel equivalent to an infinite basis Function
- It can be proven that the Standard Kernel representation is equivalent to the infinite basis function
- This is possible because it depends on a limited number of data points, and the regularization term heavily penalizes higher order polynomial
- <img width="696" height="820" alt="image" src="https://github.com/user-attachments/assets/46dbcf1c-06a7-4fbf-a262-7d3993234f13" />
- <img width="691" height="451" alt="image" src="https://github.com/user-attachments/assets/167dfae9-4005-437a-83a2-c5c0408229a1" />
<br><br>
- A Gaussian RBF Kernel can also be represented in terms of this infinite series problem.
- This can be done due to the exponential term being expanded as in the Taylor series
- <img width="607" height="875" alt="image" src="https://github.com/user-attachments/assets/7daa0f5c-5b78-491d-9998-413647fa9cbb" />

# Day 17 - 04/04/2026
## Alternatives to RAG
### Long Context Windows
#### Pros
- No RAG infra required, all information is dumped in the context window
- Retrieval lottery avoidance - Reduces the chance of retrieving irrelevant documents
- Whole book problem solved - If a question is asked like what was not in a particular release, traditional RAG might retrieve all documents that are for the release. Since the entire context is passed, the long context mitigates that risk to an extent
#### Cons
- Re-reading - for dynamic context, the document has to be rewritten every time
- Needle in the haystack - If it's a very specific retrieval, like one line within a 500-page document, this approach is prone to hallucinations
- If the dataset is too large, this approach is not feasible
### Vectorless RAG
- Here, the idea is to create a content table of index based on important events in the document.
- Each of these forms a node of a tree
- These main events can be linked to specific sub-chapters within them
- These sub-chapters form sub-nodes.
- The idea is to do a tree-based traversal when a user queries something.
- Context retrieval is based on any tree-based algorithm by traversing to the leaf node, which is a pointer to pages where the required context exists.
- LLM makes the tree, so parsing is easy for them
- This can only be done by thinking/reasoning models, so it takes more time.
# Day 16 - 03/04/2026
## How does Evaluation Work?
- There are 3 types of evaluations: Code-based evals, LLM-as-a-judge, and human annotations
- <img width="822" height="585" alt="image" src="https://github.com/user-attachments/assets/fca0b292-90e6-4a49-8c38-f5b03189441c" />
<br><br>
- These skills can be applied to the router, or the path, or a particular skill or function
- For the router, we can evaluate whether the Function Calling was correct and if the parameters it passed to those functions were correct.
- Skills can be evaluated both using standard LLM or code-based evals
- <img width="1081" height="557" alt="image" src="https://github.com/user-attachments/assets/fe46ebce-b4c0-4215-8ab2-5f52a0325dfa" />

# Day 15 - 02/04/2026
## How to set up tracing
- Tracing can be set up either with the 'with' clause or tracer decorator on a function
- Primarily, there are 3 types of tracing calls: tracer.tools, tracer.agents, and tracer.chain
- While using the 'with' clause, we need to include tracer. set_input and set_output to log the calls.
- For the function decorator, the input and output of the function are captured by default.
- There are a few standard APIs for LLMs that can be defined one time, which will capture all the calls.
- Below is an example for both the decorator and the 'with' clause
```python
tracer_provider = register(
    project_name=PROJECT_NAME,
    endpoint= get_phoenix_endpoint() + "v1/traces"
)
tracer = tracer_provider.get_tracer(__name__)
OpenAIInstrumentor().instrument(tracer_provider = tracer_provider)
@tracer.tool()
def lookup_sales_data(prompt: str) -> str:
    """Implementation of sales data lookup from parquet file using SQL"""
    try:

        # define the table name
        table_name = "sales"
        
        # step 1: read the parquet file into a DuckDB table
        df = pd.read_parquet(TRANSACTION_DATA_FILE_PATH)
        duckdb.sql(f"CREATE TABLE IF NOT EXISTS {table_name} AS SELECT * FROM df")

        # step 2: generate the SQL code
        sql_query = generate_sql_query(prompt, df.columns, table_name)
        # clean the response to make sure it only includes the SQL code
        sql_query = sql_query.strip()
        sql_query = sql_query.replace("```sql", "").replace("```", "")

        with tracer.start_as_current_span(
            "execute_sql_query", 
            openinference_span_kind="chain"
        ) as span:
            span.set_input(sql_query)
            # step 3: execute the SQL query
            result = duckdb.sql(sql_query).df()
            span.set_output(value=str(result))
            span.set_status(StatusCode.OK)
        
        return result.to_string()
    except Exception as e:
        return f"Error accessing data: {str(e)}"
```

# Day 14 - 01/04/2026
## Activation Functions
- Activation functions are the ones that make the model nonlinear 
- Relu(x) - max(x,0)
- Leaky Relu - max(alpha.x,0)
- sigmoid
- <img width="495" height="148" alt="image" src="https://github.com/user-attachments/assets/c772ba1f-f2ec-4fa5-80df-548e95847bd1" />


# Day 13 - 31/03/2026
## Kernel Function part 1
- Non-linear functions help to predict data in the real world better
- The idea is to use multiple basis functions to transform a nonlinear relationship into linear functions so that we can solve for parameter theta
- Primarily 2 types of adaptive basis functions that are used are Kernel functions and Neural Networks.
- Kernel function is about finding similarity between all points provided in the distribution with itself, and then using that Kernel matrix to solve for theta
- <img width="708" height="785" alt="image" src="https://github.com/user-attachments/assets/8d76e836-3094-485c-b18d-408295265862" />
<br><br>
- So the final form looks like below with Penalty
- <img width="608" height="184" alt="image" src="https://github.com/user-attachments/assets/5f10fe18-52e6-4f4d-9488-7d4c9ee0ad63" />
<br><br>
- Kernel functions can similarly be applied to classification problems as well.
- <img width="665" height="441" alt="image" src="https://github.com/user-attachments/assets/99d19cb1-4a86-43b5-9501-16e8a918e0c7" />


# Day 12 - 30/03/2026
## Multivariate Normal Distribution part 2
- Performing PCA on a dataset is exactly equivalent to assuming the data was generated by taking an independent, perfectly aligned Gaussian blob and rotating it. PCA simply runs that process in reverse to find the axes of the original, unrotated blob
- Using Expectation Maximization. This view can help to fill the missing data.
- <img width="808" height="735" alt="image" src="https://github.com/user-attachments/assets/cb60a996-6371-475d-8b66-297dba475f14" />
<br><br>
- If MLE is performed on MVN, the resulting mean and variance are equal to the empirical mean and variance
- <img width="904" height="861" alt="image" src="https://github.com/user-attachments/assets/34a41c88-f68a-4809-bf51-87f630a218ca" />



# Day 11 - 29/03/2026
## Multivariate Normal Distribution part 1
- MVN distribution is characterized by distribution in more than one dimension, such that there is a mean vector with a collection of all means and a covariance matrix sigma with all the covariances between various dimensions
- It is represented in the form below
- <img width="924" height="961" alt="image" src="https://github.com/user-attachments/assets/66825fb6-f585-48ce-8d00-d91105c92be7" />
<br><br>
- If all Xis are independent of each other, where each xi is a normal distribution, then their concatenation is also multivariate normal
- In this case, the covariance matrix will only be a diagonal matrix with variance as the diagonal elements
- If we divide an MVN distribution into multiple parts, then the marginal distribution of each part will also be a normal distribution
- If we divide an MVN distribution into multiple parts, then the conditional distribution of each part will also be a normal distribution
- <img width="525" height="320" alt="image" src="https://github.com/user-attachments/assets/27f7f66c-3d9d-4d79-b1d5-228fed012396" />
<br><br>
- If a linear transformation is applied on mvn distribution, the transformed distribution is also MVN
- <img width="860" height="823" alt="image" src="https://github.com/user-attachments/assets/2e1b295b-2b15-4ed2-b016-e083af79c331" />
<br><br>
-


# Day 10 - 28/03/2026
## Expectation Maximization Algorithm
- It is an approximation of the maximum log likelihood estimate.
- The core idea is to use coordinate descent to solve a chicken-and-egg problem.
- Initially, mu sigma and pi (mixture parameter) are initialized randomly.
- Then an initial MLE estimation is performed with these values
- The E(expectation) step is to calculate the posterior using the formula. The gamma value is calculated for each point for every cluster and  indicates how much each cluster contributes to every point
- <img width="720" height="124" alt="image" src="https://github.com/user-attachments/assets/beaf1c44-4715-4a84-a3dd-007a7d724270" />
<br><br>
- The M (Maximization) step is to then use the gamma values and recalculate the mu, sigma, and pi.
<img width="731" height="463" alt="image" src="https://github.com/user-attachments/assets/f2532d49-c6e2-4125-9118-794020325bac" />
<br><br>
-This goes on till the values of mu sigma and pi converge
<br><br>

### Example
<br>
- <img width="407" height="499" alt="image" src="https://github.com/user-attachments/assets/17a013c3-6afc-4ebf-9a46-32b14b1aba34" />
-<img width="1064" height="780" alt="image" src="https://github.com/user-attachments/assets/71403119-e043-4d3c-95aa-b3f51eee1fe0" />




# Day 9 - 27/03/2026
## What is observability
- Generic software concept for having visibility of all layers of the application
- It consists of traces and spans. spans are smaller elements that sum up together to make traces
<img width="956" height="484" alt="image" src="https://github.com/user-attachments/assets/f22784d9-5ce2-4bd4-bc3a-e13e5f8d8d24" />
<br><br>
-Traces work on the Open Telemetry protocol. They have a process of instrumentation to capture and process spans, and then collectors and processors to collect and visualize those spans
<img width="827" height="494" alt="image" src="https://github.com/user-attachments/assets/d29bfa93-d6fa-464d-8959-e313045686a9" />
<br><br>
- This simplifies debugging, provides detailed production usage and then uses it to generate insights


# Day 8 - 26/03/2026
## How to create an orchestrated agent workflow
- For this example, first define the tool for data query. This is a simple DB call in SQL, where the SQL is created by the LLM
- Next, from the retrieved data, trends and insights can be generated by another tool
- Lastly, from the same queried data, visualization code can be generated. This was done in 2 steps, first the chart configuration was generated, and then the Python code was generated with those config.
- Finally, the entire workflow was orchestrated natively using OpenAI function definition schema and tool calling. This can be done in a simpler workflow using MCP.

- Below is the example that was orchestrated
  <img width="988" height="355" alt="image" src="https://github.com/user-attachments/assets/a59fd846-3fcc-403c-8cfa-92322d5d2acf" />
# Day 7 - 25/03/2026
## How to create custom scripts
- An Agent itself has 3 components
  - Router: This is the brain of the AI agent and decides which skill (or tool to call)
  - Skills/Tools: This can be custom skills that define entire workflows defined in skills.md, or can be tool calls where a Python function executes everything
  - Memory is where context, retrieved chunks, and previous history are stored
<img width="1602" height="746" alt="image" src="https://github.com/user-attachments/assets/7b34cae6-e3a2-44e5-aa16-ea221f782d43" />


# Day 6 - 24/03/2026
## How to create custom scripts
- Define the YAML frontmatter effectively
<img width="1542" height="782" alt="image" src="https://github.com/user-attachments/assets/6d672bdf-e836-4a69-9a2a-11507606f46a" />
- Provide step by step instruction in the body content
  <img width="1844" height="681" alt="image" src="https://github.com/user-attachments/assets/2666f673-5095-4d54-bcda-d1c44099f339" />
- Decide on how loose or tight the instructions have to be
  <img width="1410" height="630" alt="image" src="https://github.com/user-attachments/assets/595654ec-8e38-485c-902a-ead9f3f01937" />
- Organize all external references in a separate directory and link it from the skill boy. These references also work in terms of progressive disclosure.
  <img width="1784" height="454" alt="image" src="https://github.com/user-attachments/assets/b159178f-1bd2-4479-b544-5c5d6c043925" />


# Day 5 - 23/03/2026
## How Agent Skill can be combined
- Agent skills also come in predefined packages.
- One skill that is called skill creator is specifically useful for creating new skills as necessary.
- Multiple custom skills or prebuilt skills can be combined to create a holistic workflow.
- Anthropic has an open source skill library https://github.com/anthropics/skills

<img width="917" height="208" alt="image" src="https://github.com/user-attachments/assets/5a02b5bd-7f73-4950-ac3e-b36a689d926f" />


# Day 4 - 22/03/2026
## How Agent Skill interacts with other GenAI workflow components

- Agent skills can define specific and repeatable workflows that can use sub-agents and MCP tools.
- These can be integrated within the workflow definitions
- Think of tools like hammers, nails, etc. and the skills as the recipe of how to build a bookshelf
- Specific repeatable workflows like code analyzer agent, test case creation agent, etc., can utilize specific skills and MCP servers to execute that specific function

<img width="1905" height="735" alt="image" src="https://github.com/user-attachments/assets/fa482fb7-8430-43f5-8c45-1db73c3b6ead" />

# Day 3 - 21/03/2026
## Why use Agent Skills
- Agent skills are workflow patterns that guide an LLM on what to do
- It is more than a prompt library as it can have instructions for reading reference files, executing scripts, and other styling information
- It is more than an MCP tool calling as it can orchestrate the entire workflow, so that it guides the LLM on what to do without the LLM having to decide based on the doc string on the MCP server
- To avoid clogging the context window, agent skills work on the principle of progressive disclosure. At the start of every skill, which is instruction defined in markdown format, there is a YAML section that contains the skill name and description (sort of like the doc-string of the mcp server), which contains information on what that skill does. For all the skills, only this first part is initially loaded. Based on the user query, the LLM decides which skill is to be used. Once the skill is decided, the LLM then loads the instructions and executes any scripts or MCP server calls. That way, the context window does not overflow even if there are many skills in the skills.md file.
- The folder structure is as follows. The top-level folder is the skill name, which has to match the name definition of the YAML file

<img width="1217" height="524" alt="image" src="https://github.com/user-attachments/assets/724dc148-f9e4-4935-b270-7310211b481c" />

# Day 2 - 20/03/2026
## Expectation Maximization vs K-means
- K means algorithm is deterministic in nature. This creates a problem that if a particular datapoint is equidistant from both the centroids, the point has to be assigned to any one of the centroids randomly. This makes the assignment asymmetric. Expectation Maximization introduces the idea of a probabilistic model instead of a deterministic one. The idea is to assign probability to all the points to be placed at any one of the centroids and then taking an weigted probability for all the clusters for that point. That way, the centroid allocation is much more accurate than determinsitic apporach of k-means

- <img width="920" height="806" alt="image" src="https://github.com/user-attachments/assets/2c4de131-3dea-499a-9b40-cf809a1427bd" />


# Day 1 - 19/03/2026 
## Graph DB
- Video 8 talks about how to use Langchain to give multishot examples in the prompt and retrieve the correct chunks. The graph DB has to be created in the first place. Creating the cyphers is really difficult, but Langchain's GraphCypherQAChain can create the prompt as well as execute them at one go. Here, though, we have to define the schema in the prompt template, since we pass the graph itself as a parameter, we do not have to specify it manually

```python
CYPHER_GENERATION_TEMPLATE = """Task:Generate Cypher statement to query a graph database.
Instructions:
Use only the provided relationship types and properties in the schema.
Do not use any other relationship types or properties that are not provided.
Schema:
{schema}
Note: Do not include any explanations or apologies in your responses.
Do not respond to any questions that might ask anything else than for you to construct a Cypher statement.
Do not include any text except the generated Cypher statement.
Examples: Here are a few examples of generated Cypher statements for particular questions:

# What investment firms are in San Francisco?
MATCH (mgr:Manager)-[:LOCATED_AT]->(mgrAddress:Address)
WHERE mgrAddress.city = 'San Francisco'
RETURN mgr.managerName

# What investment firms are near Santa Clara?
MATCH (address:Address)
WHERE address.city = "Santa Clara"
MATCH (mgr:Manager)-[:LOCATED_AT]->(managerAddress:Address)
WHERE point.distance(address.location,
managerAddress.location) < 10000
RETURN mgr.managerName, mgr.managerAddress

The question is:
{question}"""



CYPHER_GENERATION_PROMPT = PromptTemplate(
input_variables=["schema", "question"],
template=CYPHER_GENERATION_TEMPLATE
)

cypherChain = GraphCypherQAChain.from_llm(
ChatOpenAI(temperature=0),
graph=kg,
verbose=True,
cypher_prompt=CYPHER_GENERATION_PROMPT,
)

prettyCypherChain("What investment firms are near Santa Clara?")
```
