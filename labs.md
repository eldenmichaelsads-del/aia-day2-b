# Enterprise AI Accelerator Workshop
## Day 2 - Part 2 - MCP
## Session labs 
## Revision 1.17 - 05/12/26

**Versions of dialogs, buttons, etc. shown in screenshots may differ from current version used in dev environments**

**Follow the startup instructions in the README.md file IF NOT ALREADY DONE!**

**NOTES:**
1. We will be working in the public GitHub.com, not a private instance.
2. Chrome may work better than Firefox for some tasks.
3. Substitute the appropriate key combinations for your operating system where needed.
4. The default environment will be a GitHub Codespace (with everything you need already installed). If you prefer to use your own environment, you are responsible for installing the needed apps and dependencies in it. Some things in the lab may be different if you use your own environment.
5. To copy and paste in the codespace, you may need to use keyboard commands - CTRL-C and CTRL-V.**
6. VPNs may interfere with the ability to run the codespace. It is recommended to not use a VPN if you run into problems.
7. When your cursor is in a file in the editor and you need to type a command, be sure to click back in *TERMINAL* before typing so you don't write over file contents. If you do inadvertently write over contents, you can use "git checkout <filename>" to get the most recent committed version.
</br></br></br>



**Lab 1 - MCP Jumpstart**

**Purpose: In this lab, we'll compare a hand-rolled API integration with an MCP-based integration and see how MCP reduces custom wiring and improves discovery.**

1. For our labs in this workshop, we have different directories with related code. For this lab, it is the *lab1* directory. Change into that directory in the terminal.
   
```
cd lab1
```
<br><br>

2. Let's first create a simple code example to invoke an API math function in the "classic" way - using a raw REST call.
   In the terminal, run the first command below to create a new file called *classic_calc.py*. 

```
code classic_calc.py
```
</br></br>

3. Here's the code for our simple API call. Paste the code below into the *classic_calc.py* file.
   
```
import requests, urllib.parse, sys

expr = urllib.parse.quote_plus("12*8")
url  = f"https://api.mathjs.org/v4/?expr={expr}"
print("Calling:", url)
print("Result :", requests.get(url, timeout=10).text)
```

![Creating classic_calc.py](./images/mcp4.png?raw=true "Creating classic_calc.py")
</br></br>

4. Save your changes (CTRL/CMD/OPTION + S). Now, run the code using the command below. You should see the expected answer (96) printed out. Notice that you needed to **know the endpoint, URL-encode the call, and parse the response** yourself. This is only for one tool, but imagine doing this for multiple tools.

```
python classic_calc.py
```

![Running classic_calc.py](./images/aia2b15.png?raw=true "Running classic_calc.py")

<br><br>

5.  Now, let's see how we can use an MCP server to do this. There is an existing MCP server for simple calculator functions that we're going to be using in this lab.  It uses the streamable http protocol. The code is in GitHub at https://github.com/skillrepos/calculator-mcp if you are interested. Start a running instance of the server by using *npx* (a Node.js CLI). We'll start it running on port 8931. Run the command below and you should see output like the screenshot shown.
   
```
npx -y github:skillrepos/calculator-mcp --port 8931
```

![Running remote MCP server](./images/aia2b16.png?raw=true "Running remote MCP server")
<br><br>


6. Now, let's open an additional terminal so we can run our custom code. You can use the "+" control in the upper right of the terminal to add a new terminal or just split the terminal. As shown here, we're splitting the terminal by clicking on the "down arrow" to the immediate right of the plus and selecting *Split terminal*.

![Splitting terminal](./images/mcp96.png?raw=true "Splitting terminal")
<br><br>

7. We have a small program that uses a MCP client to connect to a server and display information about available tools from the server. Let's use it to see what functions this MCP server provides. It assumes localhost and takes a port and transport as arguments. Since our server now speaks Streamable HTTP on the `/mcp` path, we pass `mcp` as the transport argument. Run it with the command below:

```
python ../tools/discover_tools.py  8931 mcp
```

![Discovering tools](./images/aia-2-38.png?raw=true "Discovering tools")

<br><br>


8. Next, let's see how we can create a minimal client to use the MCP server. Create a new file called *mcp_client.py*. We'll add code for this in the next step.

```
code mcp_client.py
```
</br></br>

9. Now paste the code below into the file. Make sure to save your changes when done.

```
import asyncio
from fastmcp import Client

# latest version of FastMCP is async, so we need the async block
async def main():
    # The string URL is enough – FastMCP auto-detects the transport
    # (/mcp endpoints use the current Streamable HTTP transport)
    async with Client("http://127.0.0.1:8931/mcp") as client:
        # Discover available tools
        tools = await client.list_tools()
        print("Discovered tools:", [t.name for t in tools])

        # invoke 'mul' w/o worrying about HTTP, auth, or schema
        result = await client.call_tool("mul", {"a": 12, "b": 8})
        print("12 × 8 =", result)        # → 96

if __name__ == "__main__":
    asyncio.run(main())
```
<br><br>

10. Notice that within this code we didn't have to code in endpoint formats, juggle query strings, or handcraft JSON schemas. Also, the server advertises all tools dynamically. In the second terminal, run the client with the command below and you should see output similar to the screenshot below. 

```
python mcp_client.py
```

![Running client](./images/mcp7-new.png?raw=true "Running client")
</br></br>

11. Finally, let's build out a simple agent implementation that uses tools from this server in conjunction with a local LLM to respond to a prompt. We'll assemble the agent code again using the *diff and merge* approach. Run the command below and you can scroll down through the differences and merge them in to complete the code. When done, just click the "X" in the tab at the top to close this view.

```
code -d ../extra/agent_mcp.txt agent_mcp.py
```

![Diff view](./images/ae60.png?raw=true "Diff view")
</br></br>

12. Now, you can run the agent to see it in action. When this runs, it will show you the LLM's output and also the various tool calls and results. Note that it will take a while for the LLM to process things since it is running against a local model in our codespace. Also, since we are not using a very powerful or tuned model here, it is possible that you will see a mistake in the final output. If so, try running the agent code again. (Notice that we are using a different problem this time: 12x8/3)

```
python agent_mcp.py
```

![Running agent](./images/mcp81.png?raw=true "Running agent")
</br></br>

You can stop the MCP server in the original terminal via CTRL-C.

<p align="center">
<b>[END OF LAB]</b>
</p>
</br></br></br>

**Lab 2 - MCP Features**

**Purpose: - In this lab, we'll use the Explorer tool to understand more about the different features that can be provided by MCP servers**

1. Change into the *lab2* directory in the terminal.
   
```
cd ../lab2
```
<br><br>

2. In this directory, we have an example MCP server with tools, a prompt, and a resource.  It's designed as a "travel assistant" example. Open the file and take a look at the code. You can use the command below for that or click on it in the files list. The numbered comments highlight the key parts.

```
code mcp_travel_server.py
```
<br><br>

3. Now, let's start the server running. Issue the command below in the terminal. You should see the code start up and say it is running on localhost (127.0.0.1) and availale on port 8000. (

```
python mcp_travel_server.py
```

![Running server](./images/mcp111.png?raw=true "Running server")
<br><br>


4. Let's use the MCP Explorer tool to look at items in the server. The server will be running in one terminal. In another terminal, start the explorer with the command below. Once it starts, you'll see a popup with a button to "*Open in Browser". Click on that to open it. (As shown the command assumes you are in the root directory. If not, use *../scripts* instead of *scripts*.)

```
python scripts/mcp_explorer.py http://localhost:8000/mcp 5000
```

![Start explorer](./images/mcp109.png?raw=true "Start explorer")
<br><br>


5. You should automatically be connected to the server. The *Prompts* item will be selected by default. (If the prompt is not shown, you can click on *Prompts*.)

![Resources](./images/aia2b4.png?raw=true "Resources") 
<br><br>


6. As shown in the *Arguments* section below the prompt text, this prompt takes a *city* as an argument. Click on the *Get Prompt* button and you'll see a dialog pop up at the top. It's asking for an argument to fill in to show what the instantiated prompt would look like. Enter the text below (note this is in JSON format).

```
{"city": "Paris"}
```

![Prompt](./images/mcp123.png?raw=true "Prompt") 
<br><br>

7. Click *OK* and you'll see the prompt result (with your argument) displayed. Click OK when done.

![Completed prompt](./images/mcp124.png?raw=true "Completed prompt") 
<br><br>

8. Next, let's take a look at the resources available from the server. Click on the *Resources* button, then *Read Resource*. What you'll see is the resource with the major cities provided by the server.

![Resources](./images/aia2b5.png?raw=true "Resources") 
<br><br>

9. Finally, let's take a look at the tools available from the server. Click on *Tools*. You'll see two tools defined - one to calculate distance and one to convert currency.

![Tools](./images/aia2b6.png?raw=true "Tools") 
<br><br>


10. Let's try running the distance_between tool. Select the tool in the list. Underneath, you'll see the input fields for the tool. You can try any latitude and longitude values you want and then click *Execute to see the results. (The example used in the screeshot - 40,74 and 51, .12 - equates roughly to New York and London.)

![Running tool](./images/aia2b7.png?raw=true "Running tool") 
<br><br>

11. In preparation for other labs, you can stop (CTRL+C) the running instance of mcp_travel_server.py in your terminal to free up port 8000. You can also close the browser tab that has the explorer running in it.

<br><br>

<p align="center">
<b>[END OF LAB]</b>
</p>
</br></br></br>


**Lab 3 - Security and Authorization in MCP**

**Purpose: This lab shows how to add an external authorization server and verify how authorized and unauthorized MCP requests are handled.**

1. Change into the *lab3* directory in the terminal.
   
```
cd ../lab3
```
<br><br>


2. In this directory, we have an example authorization server, a secure MCP server, and a secure MCP client. "Secure" here simply means they use a bearer token running on localhost, so they are not production-ready, but will serve us for this lab. It's designed as a "travel assistant" example.

   To look at the code for the files, you can open any of them by clicking on them in the explorer view to the left in the codespace or click on the table item, or using the  "code <filename>" command in the terminal. The numbered comments in each file highlight the key parts. Also, the table below suggests some things to notice about each.

</br></br>   

| **File**               | **What to notice**                                                             |
|------------------------|--------------------------------------------------------------------------------|
| **[`auth_server.py`](lab3/auth_server.py)**   | `/token` issues a short-lived JWT; `/introspect` lets you verify its validity. |
| **[`secure_server.py`](lab3/secure_server.py)** | Middleware rejects any request that’s missing a token or fails JWT verification.|
| **[`secure_client.py`](lab3/secure_client.py)** | Fetches a token first, then calls the `add` tool with that bearer token.        |

</br></br>

3. Start the **authorization** server with the command below and leave it running in that terminal.

```
python auth_server.py
```

![Running authentication server](./images/aia2b9.png?raw=true "Running authentication server") 
<br><br>

4. Switch to the other terminal or open a new one. (Over to the far right above the terminals is a "+" to create a new terminal.) Then, let's verify that our authorization server is working with the curl command below and save the token it generates for later use. Run the commands below in the split/new terminal. Afterwards you can echo $TOKEN if you want to see the actual value. (**Make sure to run the last two commands so your token env variable will be accessible in new terminals.**)

```
export TOKEN=$(
  curl -s -X POST \
       -d "username=demo-client&password=demopass" \
       http://127.0.0.1:9000/token \
  | jq -r '.access_token'        
)

echo "export TOKEN=$TOKEN" >> ~/.bashrc   
source ~/.bashrc 
```
</br></br>
![curl and add new terminal](./images/aia2b10.png?raw=true "curl and add new terminal") 

(Optional) If you want to look deeper at the token, you can echo the token string and paste it in at https://jwt.io 
<br><br>


5. Now, in that second terminal, make sure you are in the *lab3* directory, and start the secure **mcp** server.

```
cd ../lab3 (if needed)
python secure_server.py
```
<br><br>


6. Open another new terminal (you can use the "+" again) and run the curl below to demonstrate that requests with no tokens fail. When you run this you will see a "401 Unauthorized" response with a detailed error message noting "Missing token".

```
cd lab3 

curl -i -X POST http://127.0.0.1:8000/mcp \
     -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","id":"bad","method":"list_tools","params":[]}'
```

![500 error and switching terminals](./images/aia-2-37.png?raw=true "500 error and switching terminals") 
<br><br>


7. In the terminal where you ran that last curl, you can run the secure client. You should see output showing that it ran the "add" tool and the results. Behind the scenes it will have A) POSTed to /token B) Connected to /mcp  with Authorization: Bearer ...  C) Called the secure tool.

```
python secure_client.py
```

![Running the secure client](./images/aia2b11.png?raw=true "Running the secure client") 
<br><br>


8. If you want, you can introspect the token we created with the curl command below.

```
curl -s -X POST http://127.0.0.1:9000/introspect \
     -H "Content-Type: application/json" \
     -d "{\"token\":\"$TOKEN\"}" | jq
```

![Introspecting token](./images/aia2b12.png?raw=true "Introspecting token") 
<br><br>


9. Finally, you can show that breaking the token breaks the authentication. Run the curl command below. 

```
BROKEN_TOKEN="${TOKEN}corruption"
curl -i -X POST http://127.0.0.1:8000/mcp \
     -H "Authorization: Bearer $BROKEN_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","id":2,"method":"add","params":{"a":1,"b":1}}'
```
</br></br>
Then look back at the body of the response from running that, you should see an error message.
</br></br>

![Invalid token](./images/aia-2-30.png?raw=true "Invalid token") 

</br></br>

10. When you're done, you can stop (CTRL+C) the running authorization server and the secure mcp server.
   
<p align="center">
<b>[END OF LAB]</b>
</p>
</br></br></br>

**Lab 4 - Building a Customer Support Classification MCP Server**

**Purpose: In this lab, we'll build an MCP server that uses classifications and prompt templates for OmniTech customer support. The server will index the OmniTech knowledge base PDFs and provide RAG-based support for common customer queries.**

1. First, let's understand what we're building. The classification approach for customer support:
   - **Server**: Support query catalog, PDF indexing, knowledge retrieval, prompt templates
   - **Client**: LLM execution, workflow orchestration, response generation

   This creates a production-ready customer support system - just update server configuration to add new support categories.

   First, change back to the root directory of the project if not there.

```
cd /workspaces/aia-day2-b
```

<br><br>

2. We have a skeleton file for our new classification server that shows the structure. Let's examine it and then build it out using our familiar diff-and-merge approach.

```
code -d extra/mcp_server_support_solution.txt mcp_server_classification.py
```

<br>

As you review the differences, note the key components:
   - **CANONICAL_QUERIES**: A catalog of customer support query types:
     * `account_security`: Password resets, 2FA, account recovery
     * `device_troubleshooting`: Technical issues and device problems
     * `shipping_inquiry`: Order tracking and delivery information
     * `returns_refunds`: Return policies and warranty claims
     * `general_support`: General customer assistance
   - **PDF Indexing**: Automatic indexing of OmniTech knowledge base PDFs on startup
   - **Classification tools**: `classify_canonical_query()` matches customer questions to support categories
   - **Knowledge retrieval**: `vector_search_knowledge()` and `get_knowledge_for_query()` for RAG
   - **Template tools**: `get_query_template()` returns customer support prompts

<br>

![Updating the MCP server](./images/aia2b13.png?raw=true "Updating the MCP server") 

<br><br>

3. Merge each section by clicking the arrows. Pay attention to:
   - How customer support queries are defined with category-specific templates
   - The PDF indexing process that runs automatically on startup
   - How each support category searches only relevant PDF documents
   - The keyword matching logic that identifies support intent
   - How templates use `{knowledge}` placeholder for retrieved documentation

<br><br>

4. When finished merging, save the file by closing the tab. Now start the new server:

```
python mcp_server_classification.py
```

![Running the MCP server](./images/aia2b17.png?raw=true "Running the MCP server") 

<br><br>

5. The server should start and initialize its knowledge base. (You can scroll back up to see some output.) It will do:

   - Loading of the embedding model (all-MiniLM-L6-v2)
   - Initialization of ChromaDB at ./mcp_chroma_db
   - **PDF Indexing**: Automatic indexing of OmniTech knowledge base:
     * Account Security Handbook
     * Device Troubleshooting Manual
     * Global Shipping Logistics
     * Returns Policy 2024
   - Creation of vector collection with categorized chunks

  The server now provides customer support tools:
   - **Knowledge Search** : RAG-based semantic search through PDFs
   - **Classification** : Support query intent classification
   - **Templates** : Customer support prompt templates
   - **Knowledge Retrieval** : Category-specific documentation retrieval
   - **Validation** : Query validation tools
   - **Statistics** : Knowledge base statistics
  

![Running the MCP server](./images/aia-2-32.png?raw=true "Running the MCP server") 

<br><br>

6. Here's the knowledge base architecture:
    - The MCP server owns and manages the entire knowledge base
    - All OmniTech PDFs are automatically indexed into ChromaDB
    - Each document chunk is categorized (security, troubleshooting, shipping, returns)
    - Semantic search enables intelligent answer retrieval
    - Multiple support agents can share the same knowledge base

Let's see the list of tools the MCP server makes available. We can run the discover tool again for this.  Run it in a separate terminal as shown below (adjust the path if needed).

```
python tools/discover_tools.py 8000 mcp
```

<br><br>

7.  You should see several customer support tool categories:
   - **Knowledge search tools**: `vector_search_knowledge`, `get_knowledge_for_query`
   - **Classification tools**: `classify_canonical_query`, `get_query_template`, `list_canonical_queries`
   - **Validation tools**: `validate_support_query`
   - **Statistics tools**: `get_knowledge_base_stats`

![Discover tools](./images/aia-2-39.png?raw=true "Discover tools") 

<br><br>

8. The server is now ready to handle customer support queries using the OmniTech knowledge base. It can classify support requests, retrieve relevant documentation, and provide structured templates for consistent responses. In the next lab, we'll build an agent that leverages these capabilities, so you can leave it running.

9. (**OPTIONAL**) If you have extra time and want to explore the server more, you can start up our MCP Explorer tool and play with running some of the tools in the server. If you run the command below (from the root of the project), and it tries to open up another codespace instance, just close that and then run the command again.

```
 $ python ./scripts/mcp_explorer.py http://localhost:8000/mcp 5000
```

![Discover tools](./images/aia-2-46.png?raw=true "Discover tools") 


<p align="center">
<b>[END OF LAB]</b>
</p>
</br></br>

**Lab 5 - Building a Customer Support RAG Agent**

**Purpose: In this lab, we'll build a customer support agent that uses the classification server from Lab 4. This agent demonstrates the 4-step support workflow: classify → template → retrieve knowledge → execute.**

1.  Let's build out the customer support agent using our skeleton file. This agent demonstrates a **production RAG architecture** where:
   - The MCP server owns all knowledge (vector DB, PDFs, embeddings)
   - The agent is pure orchestration (no local files, no local vector DB)
   - Support queries are classified and answered using the OmniTech knowledge base
   - Direct RAG search handles exploratory questions

   This represents best practices for production customer support systems with clear separation of concerns.

```
code -d extra/rag_agent_classification_solution.txt rag_agent_classification.py
```

<br>

As you review and merge the differences, observe the key architectural patterns:
   - **Simplified imports**: No chromadb, pdfplumber, or sentence-transformers needed
   - **MCP-centric knowledge access**: All documentation comes from MCP server
   - **Query routing**: Keywords determine support category vs. exploratory search
   - **Support workflow**: 4-step process (classify → template → retrieve knowledge → execute)
   - **RAG workflow**: Direct semantic search through knowledge base
   - **Local LLM execution**: Agent only runs the LLM, knowledge comes from server

<br>

![Updating the RAG agent](./images/aia-2-40.png?raw=true "Updating the RAG agent") 

<br><br>

2.  Merge each section carefully. Notice two key functions:
   - `handle_canonical_query_with_classification()`: Orchestrates the 4-step support workflow for classified queries
   - `handle_rag_search()`: Performs direct semantic search for exploratory questions

   The agent has no local file reading, no embeddings, no vector database - everything comes from MCP.

<br><br>

3. When finished merging, save the file. Make sure your classification server from Lab 4 is still running (if not, restart it).

```
(if needed) python mcp_server_classification.py
```

Reminder: This can take a while to start...

<br><br>

4. Now start the classification agent in a second terminal:

```
python rag_agent_classification.py
```

<br><br>

5. The agent will start and explain that it uses the OmniTech knowledge base for customer support. You can try out some of the queries shown below. Note that some may take multiple minutes to process and respond.

**Account Security Questions:**
```
How do I reset my password?
Can you help me set up two-factor authentication?
What should I do if my account is compromised?
```

**Device Troubleshooting:**
```
My device won't turn on, what should I do?
How do I perform a factory reset?
The screen is frozen, how can I fix it?
```

**Shipping & Orders:**
```
When will my order arrive?
Do you ship internationally?
How can I track my package?
```

**Returns & Refunds:**
```
What is your return policy?
How long do I have to return a product?
Is my device still under warranty?
```

![Running the RAG agent](./images/aia-2-41.png?raw=true "Running the RAG agent") 

<br><br>

6. Observe the workflow differences:

    **Classified Support Queries** ("How do I reset my password?"):
    - Agent calls MCP's `classify_canonical_query(...)`
    - MCP returns: "account_security"
    - Agent calls `get_query_template("account_security")`
    - Agent calls `get_knowledge_for_query("account_security", "password reset")`
    - MCP searches only security-related documentation
    - Agent executes LLM locally with template + knowledge

    **Direct RAG Search** ("Tell me about your products"):
    - Agent calls MCP's `vector_search_knowledge("products")`
    - MCP performs semantic search across all PDFs
    - Returns relevant documentation chunks
    - Agent synthesizes response from retrieved knowledge

    **Category-Specific Search**:
    - Security queries search only Account Security Handbook
    - Troubleshooting queries search Device Manual
    - Shipping queries search Logistics documentation
    - Returns queries search Returns Policy


![Running the RAG agent](./images/aia-2-42.png?raw=true "Running the RAG agent") 


<br><br>

7. Notice the architectural benefits:
   - **Classified queries**: Use category-specific search for accurate, focused answers
   - **RAG search**: Semantic search across entire knowledge base for exploratory questions
   - **No duplication**: MCP server owns all knowledge, agent is pure orchestration
   - **Scalability**: Multiple support agents can share the same knowledge base
   - **Consistency**: Templates ensure uniform support responses
   - **Maintainability**: Update PDFs on server, all agents get new knowledge

   This centralized architecture follows best practices for production customer support systems.

  The power of this architecture is that you can add new support categories or update documentation just by modifying the server - no agent code changes needed. Type 'exit' when done to stop the agent.



<p align="center">
<b>[END OF LAB]</b>
</p>
</br></br>

<br><br>
**THE END**

