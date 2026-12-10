# What is MCP?

* MCP (Model Context Protocol) ek open standard protocol hai jo AI applications (jaise chatbots, coding assistants, automation tools) ko external data sources, tools, aur services se connect karne ka ek uniform, secure, aur reusable tarika provide karta hai.

* Ye ek common interface hai, jiske through AI models apne internal knowledge ke bahar ki duniya (files, databases, APIs, apps) ke saath interact kar sakte hain. Isse pehle har AI system ke liye alag-alag custom integrations banana padta tha, lekin MCP ek universal adapter ki tarah kaam karta hai – ek baar server banao, har jagah use karo.

---

# Purpose:

1. **Integration ki problem solve karna**  
   Pehle AI assistants ko kisi bhi naye system (Google Drive, Slack, Database, etc.) se jodne ke liye developer ko har baar alag code likhna padta tha. MCP isko **plug-and-play** bana deta hai.

2. **Duplication kam karna**  
   Ek hi service (jaise Google Calendar) ke liye alag-alag AI apps ke liye alag integration banana waste tha. MCP server ek baar banao, sab AI apps use kar sakte hain.

3. **AI ko real-world capabilities dena**  
   AI models sirf apne training data tak seemit hote hain. MCP unhe **live data fetch karne, actions perform karne, aur current information** access karne ki shakti deta hai.

4. **Security aur control**  
   MCP servers explicitly define karte hain ki kaunse tools/resources expose ho rahe hain. User decide karta hai ki AI ko kya access dena hai, aur permissions control ki ja sakti hain.

5. **Ecosystem growth**  
   Open standard hone ki wajah se koi bhi developer apna MCP server bana sakta hai aur use publish kar sakta hai, jisse poore AI community ko fayda hota hai.

---

# MCP Capabilities:

MCP ke through AI assistants ko **3 types ki cheezein** provide ki ja sakti hain:

1. **Tools (Actions)** – AI kuch kar sakta hai (file save karo, email bhejo, record update karo)
2. **Resources (Data)** – AI kuch padh/access kar sakta hai (documents, database rows, images)
3. **Prompts (Templates)** – Ready-made instructions jo AI use kar sake

In capabilities ko use karke hum **bahut saare real-world tasks** karwa sakte hain. Neeche categories ke hisaab se examples:

---

# 📦 Installation:

```bash
pip install mcp
```

Ye package `mcp` naam se PyPI par available hai. Ye **client** aur **server** dono ke liye zaroori classes provide karta hai.

---

# What is MCP Server or MCP Client:

### 1. MCP Server:

- MCP Server ek aisa program hai jo **asli kaam (task execution)** karta hai. 
- MCP Servers 100% FREE aur Open Source hain.
- MCP AI model (jaise ChatGPT ya Claude) khud kisi file ko delete nahi kar sakta, na hi aapke computer par direct koi app chala sakta hai.
- tu MCP Server ek chhota sa software code hota hai jo aapke apne computer par chal sakta hai (jaise local filesystem, sqlite database, calculatorwagairah). Isme koi alag se cloud cost nahi lagti.

* Ye pehle se bata deta hai ke *"Mere paas ye ye kaam karne ki Capabilites (tools) hain."*
* **Example:** Agar Filesystem Server hai, tu wo *"files create kar sakta hoon, padh sakta hoon aur delete kar sakta hoon."*
* **Kaise chalta hai:** Jab client isko bolta hai ke *"Ye kaam kar do"*, toh server wo kaam karke result wapas bhej deta hai.

---

### 2. MCP Client:

- MCP Client ek aisa bridge hai jo **AI Model aur MCP Server ke beech me (communication)** ka kaam karta hai.

- Ye AI assistant ke andar bitha hua ek manager hai. Ye server se poochta hai ke *"Aap kya kya kar sakte ho?"* Aur jab AI ko kisi cheez ki zaroorat hoti hai, toh ye request server tak pahunchata hai.

* **Kaam:**
    1. Server se connect hota hai.
    2. Server ke saare tools ki list AI ko dikhata hai.
    3. Jab AI kehta hai ke *"Ye tool use karo"*, toh client server ko request bhejta hai aur jawab la kar AI ko deta hai.


* **Example:** **Claude Desktop** ya **Cursor IDE** ke andar client pehle se bana hota hai.

---

# Create first MCP Server:

