# **EX-02: Cross-Platform Prompt Engineering – Comparing Methods for AI-Based Text Summarization**

### **Name:** SWETHA K

### **Register Number:** 212224230284

## **AIM**

To explore how different prompt-writing methods influence the quality of an AI-generated summary. The experiment begins with a direct instruction and then improves it by adding a role, background context, specific restrictions, and a required output layout. The summaries produced by ChatGPT and Google Gemini are examined for correctness, readability, relevance, and organization.

## **ALGORITHM**

### **Step 1: Choose the Task**

Select text summarization as the task through which the prompt-engineering methods will be tested.

### **Step 2: Prepare the Source Material**

Use a short technical passage named “Understanding Blockchain Technology”. It covers the meaning of blockchain, the way records are stored and checked, common uses, benefits, and current drawbacks.

### **Step 3: Create the Starting Prompt**

Write a simple request that asks the AI system to summarize the selected passage. This acts as the baseline for the experiment.

### **Step 4: Introduce Role-Based Instructions**

Give the AI a clear responsibility, such as acting as an experienced summarizer, and ask it to identify the central ideas in an understandable manner.

### **Step 5: Add Background Context**

Explain who will read the summary and why it is being prepared. In this experiment, the intended readers are undergraduate students who are new to blockchain.

### **Step 6: Set Specific Restrictions**

State the required length, language level, essential topics, and limits on adding unrelated information. These conditions help keep the response focused.

### **Step 7: Specify the Response Layout**

Ask the AI to arrange the summary under suitable sections, including a heading, a short introduction, important points, and a closing statement.

### **Step 8: Test the Prompts in ChatGPT**

Submit each of the five prompt versions to ChatGPT with the same source passage. Save the responses for later review.

### **Step 9: Repeat the Test in Google Gemini**

Enter the same prompts and source passage in Gemini. Keeping the input consistent makes the platform comparison more meaningful.

### **Step 10: Review the Responses**

Examine both platforms' summaries for factual correctness, clarity, coverage of the source material, length, and presentation.

### **Step 11: Build a Combined Prompt**

Bring together the useful elements from the earlier methods to form one complete instruction that clearly states the role, audience, content requirements, restrictions, and format.

### **Step 12: Draw the Findings**

Review how the summaries change as more guidance is added to the prompt. Note the differences between the two AI tools without making claims that were not tested.

---

## **INPUT**

### **Understanding Blockchain Technology**

Blockchain is a shared digital record system in which information is maintained by several computers instead of being stored under the control of one central organization. This arrangement is known as decentralization.

The information is grouped into units called blocks. Each block is connected to the previous one through a cryptographic hash, which helps reveal attempts to alter earlier records. Before a transaction is accepted, the network checks it through an agreed validation process. Two commonly discussed methods are Proof of Work (PoW) and Proof of Stake (PoS).

Blockchain has applications in digital currencies, product tracking, healthcare information systems, and digital identity services. Its strengths include transparency, protection against unauthorized changes, and reduced dependence on a central authority.

At the same time, blockchain systems can face difficulties. Some networks process transactions slowly, may not scale easily when usage increases, and can consume substantial energy when they use Proof of Work. Building and maintaining these systems can also involve considerable expense.

In summary, blockchain offers a shared and tamper-resistant approach to managing digital records. However, improving transaction speed, energy efficiency, and the ability to support more users remains important.

## **OUTPUT**

### **1. Basic Prompt**

**Prompt Used:**

Write a short summary of the passage titled “Understanding Blockchain Technology”. Include its central message.

#### **ChatGPT Response :**

Blockchain is a distributed digital record system that keeps information across several computers rather than depending on one central authority. Data is arranged in blocks, and cryptographic hashes connect these blocks to help protect earlier records from being changed. Transactions are checked using methods such as Proof of Work (PoW) and Proof of Stake (PoS).

The technology is used in digital currencies, healthcare, supply chain tracking, and identity management. Its major strengths are transparency, security, and decentralization. However, some blockchain networks experience slow transaction processing, scalability problems, high energy use, and significant implementation expenses. Overall, blockchain can support trustworthy digital record management, although its efficiency still needs improvement.

#### **Google Gemini Response :**

Blockchain can be understood as a digital ledger shared across a group of computers. Since the records are not managed by a single central body, the system follows a decentralized approach. Information is stored in blocks, which are linked through cryptographic hashes to make unauthorized changes easier to detect. Transactions are approved through procedures such as Proof of Work and Proof of Stake.

The technology supports areas such as cryptocurrency, healthcare, supply chains, and digital identity. It offers transparency and stronger record protection, but challenges include limited scalability, slower processing, energy requirements in some networks, and setup costs. Thus, blockchain is useful for shared record keeping, provided its performance limitations are addressed.

### **2. Role Prompt**

**Prompt Used:**

 Take the role of a technical-content editor. Summarize “Understanding Blockchain Technology” by selecting the main ideas and explaining them in straightforward language. Avoid minor details that do not contribute to the central message.

#### **ChatGPT Response

##### **Summary: Understanding Blockchain Technology**

Blockchain is a method of maintaining digital records across a network of computers. Rather than allowing one organization to control the complete database, the records are shared among network participants. This is called decentralization.

The important elements of blockchain are:

1. **Decentralized Storage:** Copies of the records are maintained across multiple computers instead of being held by one central authority.
2. **Blocks and Hashes:** Information is grouped into blocks, and cryptographic hashes connect the blocks while helping protect the stored data.
3. **Transaction Validation:** The network uses consensus methods such as Proof of Work (PoW) and Proof of Stake (PoS) to agree on valid transactions.
4. **Areas of Use:** Blockchain can support cryptocurrencies, healthcare records, supply chain tracking, and digital identity services.
5. **Main Benefits:** Transparency, security, and reduced dependence on a central organization are important advantages.
6. **Existing Challenges:** Slow transaction handling, scalability limits, energy use in some networks, and development costs can restrict adoption.

**Conclusion:** Blockchain provides a shared way to maintain digital records and makes unauthorized changes more difficult. Its wider use will depend on addressing performance, cost, and efficiency concerns.

#### **Google Gemini Response:**

##### **Summary: Understanding Blockchain Technology**

Blockchain is a distributed record-keeping technology in which information is shared among connected computers. It does not rely on a single authority to maintain the complete record. Instead, information is arranged into blocks and protected through cryptographic links.

- **How records are protected:** Hashes connect blocks and help identify changes made to previously stored information.
- **How transactions are approved:** Consensus approaches, including Proof of Work and Proof of Stake, allow the network to verify transactions.
- **Where it is used:** Examples include digital currencies, healthcare, supply chain operations, and identity management.
- **What it offers:** Shared records can improve transparency, security, and traceability.
- **What makes it difficult:** Processing delays, scaling requirements, energy consumption in certain networks, and implementation expenses remain concerns.

Blockchain therefore provides a useful alternative for managing shared digital records, but its practical success also depends on improving speed and affordability.

### **3. Context Prompt**

**Prompt Used:**

Prepare a learning summary of “Understanding Blockchain Technology” for undergraduate students who are encountering this subject for the first time. Explain the basic idea, how blocks and transaction validation work, where blockchain is used, and its benefits and drawbacks. Use familiar wording and briefly clarify technical terms.

#### **ChatGPT Response :**

##### **Understanding Blockchain Technology – Student Summary**

**1. Introduction**

Blockchain is a digital system for recording information across a group of computers. Since the records are shared among network members rather than controlled by one organization, it is described as a decentralized system. This can be compared to a shared record book in which several participants keep track of the same information.

**2. How the System Operates**

Information is collected into units called **blocks**. A block may contain details about transactions, the time they were recorded, and a **cryptographic hash**. A hash is a code produced from data and is used to connect one block with another.

Each block refers to the hash of the earlier block. If information in an earlier block is changed, its hash will also change, making the alteration detectable. This linking method helps protect the history of records.

Before a transaction becomes part of the blockchain, the network must agree that it is valid. This agreement is reached through **consensus mechanisms**, such as:

- **Proof of Work (PoW):** Network computers perform computational work to help confirm transactions and add blocks.
- **Proof of Stake (PoS):** The network selects validators using a process that takes their committed stake into account.

**3. Uses of Blockchain**

1. **Digital Currency:** It is used to record cryptocurrency transactions, including those involving Bitcoin.
2. **Supply Chains:** Businesses can follow the movement of products through different stages.
3. **Healthcare:** It can support the controlled storage and exchange of health-related records.
4. **Digital Identity:** It can assist with maintaining and checking identity information.
5. **Financial Services:** It can be used for recording and verifying financial activity.

**4. Benefits**

- **Transparency:** Shared records can be viewed by permitted participants.
- **Security:** Cryptographic methods help protect the records.
- **Decentralization:** The system does not depend entirely on one controlling organization.
- **Traceability:** Recorded activities can be followed through the chain.
- **Record Integrity:** Attempts to modify earlier entries can be identified.

**5. Limitations**

- **Scalability:** Some networks find it difficult to manage a growing number of transactions.
- **Transaction Speed:** Confirmation may take longer than it does in some conventional systems.
- **Energy Use:** Proof of Work can require considerable computing power and electricity.
- **Cost:** Setting up and operating a blockchain solution may be expensive.
- **Privacy:** Information recorded on public networks may be visible to other participants.

**6. Conclusion**

Blockchain is a decentralized approach to storing and verifying digital records. Blocks are connected through cryptographic hashes, while consensus mechanisms help network members agree on transactions. The technology is relevant to cryptocurrency, supply chains, healthcare, finance, and digital identity. Although it can improve transparency and record protection, issues involving speed, scalability, energy use, cost, and privacy must also be considered.

#### **Google Gemini Response :**

Blockchain is a shared digital record system that allows information to be maintained by a network instead of depending on one company or authority. One way to picture it is as a common digital register whose copies are held by many computers.

- **Basic idea:** Blockchain is a decentralized ledger. The word “decentralized” means that control is distributed rather than placed in one central location.
- **Storage and linking:** New information is collected into blocks. A cryptographic hash acts like a digital fingerprint and links each block with the one before it. If stored information is changed, the fingerprint changes too, helping the network notice the alteration.
- **Transaction checking:** Before records are added, the network follows agreement rules called consensus mechanisms. Proof of Work and Proof of Stake are two examples.
- **Practical uses:** Blockchain is associated with cryptocurrencies and can also be applied to product tracking, healthcare records, and digital identity.
- **Advantages:** It can support transparency, security, and shared control of records.
- **Challenges:** Some systems have difficulty handling many transactions, may process them slowly, use significant electricity under certain validation methods, and require investment to implement.

**In conclusion,** blockchain offers a way to share and protect digital records. Further improvements in speed, scalability, energy efficiency, and cost are needed to make it more practical in different settings.

### **4. Constraint Prompt**

**Prompt Used:**

> Summarize “Understanding Blockchain Technology” for undergraduate learners. Follow every condition below:
>
> - Keep the summary between 100 and 120 words.
> - Use plain, easy-to-understand English.
> - Mention blocks, cryptographic hashing, consensus, applications, benefits, and limitations.
> - Leave out details that are not needed for a short summary.
> - Use only facts available in the supplied passage.

#### **ChatGPT Response:**

Blockchain is a decentralized record system that stores information across several computers instead of relying on one central authority. Data is grouped into blocks, and cryptographic hashes connect the blocks to help identify changes to earlier records. Transactions are checked through consensus methods such as Proof of Work (PoW) and Proof of Stake (PoS). Blockchain is used in cryptocurrencies, healthcare, supply chain tracking, and digital identity. Its benefits include transparency, security, and shared control. However, some networks face slow transaction processing, scalability difficulties, high electricity use in certain cases, and implementation expenses. Blockchain can improve digital record management, but its speed, efficiency, and ability to handle more users still need attention.

#### **Google Gemini Response:**

Blockchain is a decentralized digital ledger that keeps records on multiple computers without depending on a central authority. Information is arranged into blocks and connected through cryptographic hashes, helping make earlier entries difficult to alter. Transactions are approved using consensus methods such as Proof of Work and Proof of Stake. Blockchain is applied in cryptocurrencies, healthcare, supply chain management, and digital identity. Its strengths include transparency, security, and decentralization. However, it can experience slow transaction processing, scalability problems, high energy requirements in some networks, and implementation costs. Overall, blockchain supports shared and secure record keeping, but improvements in speed and the ability to handle larger workloads are still necessary.

### **5. Output Format Prompt**

**Prompt Used:**

> Work as an academic summarizer preparing material for undergraduate students. Summarize “Understanding Blockchain Technology” in 100–120 words using simple English. Organize the response under these headings: **Title, Introduction, Key Points** (use bullet points), and **Conclusion**. Cover the operating process, main concepts, applications, advantages, and limitations. Keep the information accurate and avoid unrelated details.

#### **ChatGPT Response :**

##### **Understanding Blockchain Technology**

**Introduction**

Blockchain is a decentralized digital ledger that keeps information across several computers rather than under one central authority.

**Key Points**

- **Working method:** Data is placed in blocks, and cryptographic hashes connect the blocks to help protect earlier entries.
- **Validation:** Proof of Work and Proof of Stake are consensus methods used to confirm transactions.
- **Applications:** It is used in cryptocurrencies, healthcare, supply chain tracking, and digital identity.
- **Benefits:** The system supports transparency, security, and decentralized record management.
- **Limitations:** Slow processing, scalability concerns, energy requirements in some networks, and implementation expenses are challenges.

**Conclusion**

Blockchain can make digital record keeping more transparent and secure, but better speed and scalability are still needed.

#### **Google Gemini Response :**

##### **Understanding Blockchain Technology**

**Introduction**

Blockchain is a distributed digital ledger that allows records to be shared across computers without a single central controller.

**Key Points**

- **How it works:** Information is stored in blocks linked by cryptographic hashes, which help reveal changes to earlier records. Consensus methods such as Proof of Work and Proof of Stake are used to approve transactions.
- **Applications:** Common areas include cryptocurrency, supply chains, healthcare, and digital identity.
- **Advantages:** It offers transparency, security, and decentralized management.
- **Limitations:** Slow transaction handling, scalability difficulties, energy use in certain networks, and setup costs can restrict its use.

**Conclusion**

Blockchain provides a shared way to maintain digital records. Improving its efficiency and capacity will help address its main practical challenges.

---

## **CROSS-PLATFORM OBSERVATION**

The responses from ChatGPT and Google Gemini can be reviewed for each prompt style using the same set of criteria. The basic instruction provides a starting point, while role-based prompting encourages the AI to focus on important ideas. Context prompting makes the explanation more suitable for the intended student audience. Constraint prompting controls length and content, whereas output-format prompting makes the final response easier to scan.

During evaluation, check whether each summary represents the source accurately, explains the key terms clearly, stays relevant to the task, follows the requested length, and uses the requested structure. Record the actual observations from the generated responses. A platform should not be described as faster or more accurate unless that feature has been directly tested.

## **RESULT**

The experiment explored five prompt techniques for summarizing a blockchain passage using ChatGPT and Gemini. It showed that clear instructions, context, constraints, and formatting improve the relevance, clarity, and structure of AI-generated summaries. It also emphasized verifying summaries with the original content.
