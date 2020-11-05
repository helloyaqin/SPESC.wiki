# Case Study

We conducted a case study to evaluate the learnability and understandability of SPESC, two critical features in the collaborative development of smart contracts. We identify two main research questions as follows.

* **RQ1** 
Whether SPESC is easier to understand than existing smart contract programming languages? RQ1 is further divided into two sub-questions:
    - **RQ1.1** 
Whether it requires less time to understand an SPESC specification than to understand a smart contract program that is written in a smart contract programming language?
    - **RQ1.2** 
whether an SPESC specification can be more accurately understood than a smart contract program that is written in a smart contract programming language?

* **RQ2** 
Whether participants prefer SPESC to existing smart contract programming languages?

In our case study, participants were required to read two different smart contracts. Afterwards, participants were
asked some questions. We chose Solidity, which is a stateof-the-art smart contract programming language, as the language to be compared with SPESC. The details of our study
are presented as follows.

# Study Design

**Participants.** We recruited fifteen participants in total from our university. Nine participants were from Department of Computer Science; four of them were master’s students and the other five were senior bachelor’s students. Six participants were from Department of Law, and all of them were master’s students. We recruited participants from the department of law because we regard the smart contract as an interdisciplinary concept. Thus, SPESC must be easily learned and understood by experts from non-IT domains.

All the fifteen participants were randomly divided into two groups (namely, GA and GB). GA consisted of four CS students (namely, GA-CS) and three law students (namely, GA-L). GA consisted of five CS students (namely, GB-CS) and three law students (namely, GB-L).

**Smart contracts.** We chose two smart contracts (namely, Lending and Voting). Smart contract Lending is adapted from an open source Solidity program on Github. It realizes a contract that enables a borrower to raise funds from multiple lenders. If a borrower raises enough money, the borrower obtains the money and must pay the principal and interest back to each lender at the end of the agreed period. Smart contract Voting is adapted from an official example described in Solidity documents. We enhanced the official example by supporting a multi-stage voting strategy. Voters can buy tokens as their weight. They can either vote themselves or delegate other voters to vote. However, a voter cannot (transitively) delegate him-/herself to vote.

We used SPESC to re-specify the two smart contracts (namely, Lending-SP and Voting-SP) according to the source code of the two Solidity programs (namely, Lending-SO and Voting-SO). Lending-SP has 57 LOC and Lending-SO has 152 LOC; Voting-SP has 59 LOC and Voting-SO has 147 LOC. All source code is available on our website.

**Study procedure.** In the first step, we explained the goal and process of this study. All participants were told that the goal of this study is to compare SPESC and Solidity. However, they were not told that SPESC was developed by the authors to avoid any prejudice.

In the second step, we gave a one-hour tutorial in SPESC and Solidity. In the tutorial, we explained the grammar and semantics of SPESC and Solidity. Then, we gave every participant one SPESC example and one Solidity example. The two examples realized exactly the same online purchase contract. Participants were required to do their best to read the two contracts and ask questions if they encountered any problem. We closed the tutorial after each participant confirmed that he/she had no more questions.

In the third step, we asked GA and GB to read Lending-SP and Lending-SO, respectively, and to complete a questionnaire about the smart contract Lending. We timed how many seconds each participant consumed reading and completing his/her questionnaire.

The fourth step is similar to the third one. However, in the fourth step, we asked GA and GB to read Voting-SO and Voting-SP, respectively, and to complete a questionnaire about the smart contract Voting.

In the last step, we asked all participants to complete a simple survey regarding their background information and a subjective evaluation on SPESC.

**Questionnaires and data collection.** All participants were asked to complete three questionnaires during the study. Each questionnaire consists of four to six questions (including single/multiple selection questions and short answer questions). A participant must fulfill the first two questionnaires based on his/her comprehension of the smart contracts Lending and Voting. For each question, the participants must provide an answer and a location in the smart contracts where they find the answer. Both the answer and the location must be correct. The last questionnaire, which has four questions, is a simple background survey and a subjective evaluation on SPESC.

The questions asked are listed as follows, where Qx.y, the question ID, denotes the y-th question in the questionnaire x, and SS, MS and SA standard for single selection, multiple selection and short answer, respectively.

 * Q1.1 Who can call function confirm? (SS)
 * Q1.2 Which is the precondition of function refund? (SS)
 * Q1.3 What is the effect of function refund? (SS)
 * Q1.4 What is the effect of function payback? (SS)
 * Q1.5 What are the obligations of a borrower? (MS)
 * Q1.6 Summarize the main content of the contract. (SA)
 * Q2.1 Can a voter delegate him/herself to vote? (SS)
 * Q2.2 Can a voter vote if he/she has voted? (SS)
 * Q2.3 Which is the meaning of property stopTime? (SS)
 * Q2.4 What actions/functions can be performed by the chairman? (MS)
 * Q2.5 What actions/functions can be performed by a voter after the vote starts and before it stops? (MS)
 * Q2.6 What actions/functions will change the state of the vote process? (MS)
 * Q3.1 What is your programming skill? (SS)
 * Q3.2 To what extent do you know smart contract? (SS)
 * Q3.3 Which one (SPESC or Solidity) do you think is easier to learn and understand, and why? (SA)
 * Q3.4 Which one (SPESC or Solidity) do you think can facilitate the collaborative development of smart contracts, and why? (SA)

From the questions, we extracted the following data.

 * T(G)(Q) is the average completion time of questionnaire Q of group G. Q may be Q1 or Q2, and G is a group ID, i.e., GA, GA-CS, GA-L, GB, GB-CS, and GB-L.
 * P(G)(Q) is the average accuracy of question Q for group G. Q refers to a question ID (within Q1.1 and Q2.6). G refers to a group ID For example, P(GA)(Q1.1) denotes the average accuracy of question Q1.1 for group GA.
 * R(G)(Q) is the average recall of MS question Q for group G. Q refers to a MS question ID (i.e., Q1.5, and Q2.4 to
Q2.6). G refers to a group ID. For example, R(GB-CS)(Q2.4) denotes the average recall of Q2.4 for group GB-CS.
 * S(G)(Q) is the proportion of participants who prefer SPESC to Solidity when answering question Q, within group G, where Q may be Q3.3 or Q3.4, and G may be GA-CS+GB-CS or GA-L+GB-L.

T(G)(Q) contributes to RQ1.1; P(G)(Q), R(G)(Q) and S(G)(Q3.1) contribute to RQ1.2; and S(G)(Q) contributes to RQ2.

To calculate P(G)(Q), we first calculated the accuracy of Q
for each participant. If question Q is a SS/MS question, then
the accuracy of the answer to Q for a specific participant is
calculated as follows

    #correct items selected/#all items selected

To calculate the accuracy of Q1.6 (a SA question), we recruited two volunteers who did not participate in this study and asked them to review the answers of Q1.6 and give each answer a 0-to-100 score independently. The information of participants, including the participant name and the group ID, was hidden from the two volunteers. We used the average score as the accuracy of this answer.

To calculate R(G)(Q), we first calculated the recall of Q for each participant as follows

    #correct items selected/#all correct items

# Results

First, from Q3.1 and Q3.2, we learned the general background knowledge of each participant. Nine participants (i.e., the participants from the department of computer science) have strong programming skills, while the other six (i.e., the participants from the department of law) have no programming experience. Only two participants (one CS student and one Law student) have a little knowledge of smart contracts, while the remaining seven have no knowledge of smart contracts. No participant had learned any smart contract programming language before this study.

Table 1 shows the results of questionnaire 1. Regarding the completion time, a participant in GA needed 745.4 s on average to read Lending-SP and complete questionnaire 1; a participant in GB required 1551.2 s on average to read Lending-SO and complete the same questionnaire. Regarding the answer accuracy, the participants in GA achieved a > 85% accuracy for Q1.1 to Q1.5, and the participants in GB got a < 65% accuracy only. P(GA)(Q1.6) decreased to 58.6%, while P(GB)(Q1.6) became worse (i.e., 21.9%). In total, for all the questions in questionnaire 1, GA obtained an average accuracy of 86.0%, and GB obtained an average accuracy of 39.4%.

Table 2 shows the results of questionnaire 2. Regarding the completion time, a participant in GA needed 1338.3s on average to read Voting-SO and complete questionnaire 2; a participant in GB needed 698.6 s on average to read Voting-SP and complete the same questionnaire. Regarding the answer accuracy, for most questions (i.e., Q2.2, Q2.3, Q2.4, and Q2.5), the participants from GB obtained an accuracy of ≥ 75%; the participants from GA obtained an accuracy of ≤ 60% for most cases (i.e., Q2.1, Q2.2, Q2.3, and Q2.6). In total, for all the questions in questionnaire 2, GA obtained an average accuracy of 55.3%, and GB obtained an average accuracy of 76%. For Q2.4, Q2.5 and Q2.6, GA achieved an average recall of 71.03%, and GB achieved an average recall of 79.17%.

### TABLE 1. RESULTS OF QUESTIONNAIRE 1

| |GA-CS|GA-L|GA|GB-CS|GB-L|GB|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|T(G)(Q1)|762.8|722.3|745.4|1551.2|1193.7|1439.6|
|P(G)(Q1.1)|100%|100%|100%|20.0%|66.7%|37.5%|
|P(G)(Q1.2)|100%|100%|100%|80.0%|0.0%|50.0%|
|P(G)(Q1.3)|75.0%|100%|85.7%|60.0%|66.7%|62.5%|
|P(G)(Q1.4)|75.0%|100%|85.7%|0%|0%|0%|
|P(G)(Q1.5)|83.5%|89.0%|85.9%|63.4%|66.7%|64.6%|
|R(G)(Q1.5)|100%|100%|100%|80.0%|100%|87.50%|
|P(G)(Q1.6)|70.0%|43.3%|58.6%|14%|35.0%|21.9%|
|P(G)(Q1AVE)|83.9%|88.7%|86.0%|39.6%|39.2%|39.4%|

### TABLE 2. RESULTS OF QUESTIONNAIRE 2

| |GA-CS|GA-L|GA|GB-CS|GB-L|GB|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|T(G)(Q2)|1264.0|1437.3|1338.3|664.2|756.0|698.6
|P(G)(Q2.1)|50.0%|33.3%|42.9%|60.0%|0.0%|37.5%
|P(G)(Q2.2)|50.0%|33.3%|42.9%|100%|33.3%|75.0%
|P(G)(Q2.3)|25.0%|66.7%|42.9%|100%|66.7%|87.5%
|P(G)(Q2.4)|75.0%|55.6%|66.7%|100%|100%|100%
|R(G)(Q2.4)|100%|83.3%|92.9%|100%|100%|100%
|P(G)(Q2.5)|95.0%|58.3%|79.3%|100%|100%|100%
|R(G)(Q2.5)|62.5%|41.7%|53.6%|70.0%|83.3%|75.0%
|P(G)(Q2.6)|91.8%|11.0%|57.1%|90.0%|0.0%|56.3%
|R(G)(Q2.6)|100%|16.7%|66.7%|100%|0.0%|62.5%
|P(G)(Q2AVE)|64.5%|43.0%|55.3%|91.7%|50.0%|76.0%
|R(G)(Q2AVE)|87.50%|47.22%|71.03%|90.00%|61.11%|79.17%

### TABLE 3. RESULTS OF QUESTIONNAIRE 3

| |GA-CS+GB-CS|GA-L+GB-L|
|:-:|:-:|:-:|
|S(G)(Q3.3)|88.9%|100%|
|S(G)(Q3.4)|55.6%|100%|

Table 3 shows the results of questionnaire 3. For question Q3.3, 88.9% CS students (i.e., 8 of 9 CS students) and
all Law students agreed that SPESC is easier to learn and understand than Solidity. Regarding the reason for their choice, the participants mentioned that SPESC is close to a real contract in terms of terminology and structure and is more concise, and that its natural-language-like grammar is very helpful to non-IT practitioners. For question Q3.4, 55.6% CS students and all Law students agreed that SPESC is better for collaborative development than Solidity. Regarding the reason for their choice, the participants mentioned that SPESC does not require any programming knowledge and that SPESC is friendly to non-IT practitioners and can alleviate their fears and pains of reading and writing programs. As for the other 44.4% CS students, they thought that Solidity was not that hard to learn, even for a non-IT practitioner. However, such a belief seemed in conflict with the fact that those CS students used less time to reach a higher accuracy when reading an SPESC specification.

# Answers to RQs

Based on the results presented in Tables 1, 2 and 3, we answer the research questions as follows.

For **RQ1.1**, our answer is **Yes**—understanding an SPESC specification requires less time than understanding a smart contract program written in a smart contract programming language. As shown in Tables 1 and 2, T(GA)(Q1) < T(GB)(Q1) and T(GB)(Q2)< T(GA)(Q2) . This implies that no matter which group they came from, the participants who read the SPESC version understand the contract significantly more quickly than the participants who read the Solidity version.

For **RQ1.2**, our answer is **Yes**—an SPESC specification can be more accurately understood than a smart contract that is written in a smart contract programming language. As shown in Tables 1 and 2, P(GA)(Q1) > P(GB)(Q1), and P(GB)(Q2) > P(BA)(Q2) and R(GB)(Q2) > R(GA)(Q2). For most cases, the answers given by the participants who read the SPESC version are significantly more precise than the answers given by the participants who read the Solidity version (in terms of accuracy and recall values). This implies that no matter which group they came from, the participants who read the SPESC version understood the contract better than the participants who read the Solidity version.

By summarizing the answers to **RQ1.1** and **RQ1.2** and based on S(GA-CS+GB-CS)(Q3.1) and S(GA-L+GB-L)(Q3.1), our answer to **RQ1** is **Yes**—SPESC is easier to understand than existing smart contract programming languages in terms of the comprehension time and accuracy and user evaluation. Although Solidity is similar to Javascript, with which the CS students are very familiar, the CS students still performed better when they were reading and comprehending SPESC specifications. This result consolidated our answer that SPESC is easier to learn and understand.

For **RQ2**, our answer is **Yes**—participants did prefer SPESC to existing smart contract programming languages. Based on S(GA-CS+GB-CS)(Q3:1), S(GA-L+GB-L)(Q3:1), S(GA-CS+GB-CS)(Q3:2), and S(GA-L+GB-L)(Q3:2), participants considered SPESC to be better than Solidity in terms of learnability, understandability and collaborative development. All Law students chose SPESC for both questions. This indicates that SPESC has greater potential to be accepted by non-IT experts in the collaborative development of smart contracts.

Regarding S(GA-CS+GB-CS)(Q3:2), about 45% CS students thought Solidity was better for collaborative development. We assume the major reason is that the CS students have been trained to communicate and collaborate via source code, and it is difficult for them to understand how painful it is for a Lawyer or a business expert to learn and use a programming language and to talk to a developer.

**Threats to validity.** This study mainly suffers from a threat to external validity that the participants and the smart contracts used in this study may not represent real practitioners and smart contract systems. In the future, we will repeat this study in a real industrial context.