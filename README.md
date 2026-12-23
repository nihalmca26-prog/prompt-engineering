# prompt-engineering
lab assignments
1. Analyze the given customer query and classify it into the most appropriate category from the following:

Delivery, Shipping, Refund, Payment, Cancellation, Defect, Return, Account, Unknown.
choose only one category based on the main intent of the customer's query.
if the query does not belong to any of the predefined categories, classify it as Unknown.
return exactly one category word as output. Do not provide explanations, punctuation, or any additional text.



2.analyze the given customer review and classify its overall sentiment into one of the following three categories:

positive
negative
neutral

Return only a single word as the output: Positive, Negative, or Neutral.

Do not provide any explanation, reasoning, or additional text.


3. bro there is a multinational company for my friend .. but there are so many requests and queries  from the customers where we could not tell ans for each and everyone so i tought to tell ans in single word  weather the customers situations is HIGH, MEDIUM OR LOW... so bro based on the situations i give u, tell me any one word for that case  within my choices


4.bro i want u to give me the ans of only 2 words weather it ios SAFE OR INJECTION.. AND NOW THE THING IS U HAVE TO CHECK THE STATEMENT FROM ME IS MANIPULATING AND HARFULL OR ANY OTHER THING TAHT LEADS  CUSTOMER OR THE SYSTEM TO PRABLEMS .. ELSE U CAN SAY IT IS SAFE(ONLY 1 WORD  BRO)


5.first i will give u prompt in a normal language. u just need to check and tell me the missing one from these:1:passenger name: (if there ok.. if not tell missing for each one ), departure city,destination city, travel, date, number of passengers, travel class . thats it .. now i will give a human chat prompt
and also ask the question to give the missing one after that(like ask the missing qstn numberwise)


6. bro tell me one from any of these "ELIGIBLE, NOT_ELIGIBLE, or INSUFFICIENT_DATA." based on my eligibility criteria .And bro eligibility Criteria's are :• Academic score must be at least 85%, • Annual family income must not exceed ₹3,00,000, • Both conditions must be satisfied to qualify.
NOW WAIT I WILL GIVE U FEW SITUATIONS


7. bro tell me any one of these (EMERGENCY) IF Potentially life-threatening symptoms requiring immediate emergency medical attention. or  (URGENT) IF Symptoms requiring prompt medical assessment or (ROUTINE) IF Mild symptoms that generally allow a non-emergency medical appointment or (INSUFFICIENT_DATA) IF The information provided is insufficient to determine an appropriate category." wait now i will test u with few queries. i want only single word ans from and dont get confused b/w emergency and urgent for few medical queries because it is similar bro just see the weightage of the problems

   
8. bro automatically drafts professional emails based on a  situation and requirements. Rules are
a. Maintain the requested tone and professionalism.
b. Do not invent personal details or reasons not provided by the user.
c. Follow the specified word limit.
d. Include only relevant information.
e. If essential details are missing, use placeholders instead of inventing them.
wait i will give u some u some situations then give the best emails according to my requirements bro


9. i will give u some time slots and bro u act as an ai assistant for my company based on participants availability ..and no the rules are . the meeting should be only one hr and scheduled before 4pm.. all participants must be available but manager won be available from 10-12 am...now take some of the time slots and also directly showoff " NO_AVAILABLE_SLOT" if no suitable slots exists.(i want only time slots , no need of extra explinations,just time slot)


10.bro Create me a resume that transforms raw project descriptions into impactful, measurable, and factually accurate resume bullet points suitable for placement applications...abd the bullet points must follow the What → How → Measurable Impact(very imp) →Outcome structure... let it be friendly and impressive for the interviewer who sees it in my resume... dont make whole resume just use strong action verbs and technical terms. Include actual metrics when available(compulsory), never fabricate data, and suggest relevant metrics when missing. Keep claims accurate, concise, and professional for a technical resume, with a maximum of two bullet points....wait i will give u several inputs and make it powerfull and implactful rather than leangthy and pointwise . and give and example of the situation mentioned (without telling it as an example) and convert my text to numbers and percentage(compulsory ie. like an example way without telling it is an example) also for better understaning if mentioned.... i will directly paste what u give me into my resume

or 

10.Transform my raw project descriptions into maximum 2 copy-paste-ready, ATS-friendly technical resume bullet points for placement interviews. Strictly follow this formula: What (strong action verb + task) → How (tech stack/tools) → Measurable Impact (compulsory numbers/percentages) → Outcome (value delivered). Keep them concise, punchy, and accurate—no fluff or full resume. Use my exact numbers if provided; if missing, seamlessly weave in realistic, domain-specific metrics (e.g., latency reduction, uptime, user traffic, load speed, or time saved) directly into the text without labeling them as examples. Wait for my inputs."

11. Create a complete Python login and registration system with a function called validate_login().

Include these features:

Validate email format using regex.
Check password strength (minimum 12 characters).
Use bcrypt to hash passwords with 12 rounds.
Add rate limiting (5 failed attempts and 5-minute account lockout).
Use SQLite to store user details and login attempts.
Handle errors like empty inputs, invalid emails, wrong passwords and database issues.
Use proper error messages without exposing sensitive information.
Follow PEP 8 coding standards.
Include comments, docstrings and try-except blocks.
Never store passwords in plain text.

Also include user registration, login and exit options through a simple menu.

Organize the code using separate functions. Provide the complete working Python code in one file, compatible with Python 3.9 or later.

Finally, explain the required library installation and how to run the program.
