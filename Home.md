![picture1](https://github.com/clairendo4/KDM-ICP3/blob/main/screenshots/1.png)
SCREENSHOTS
![](https://github.com/clairendo4/KDM-ICP3/tree/main/screenshots)

DESCRIBTION
For this ICP, I made use of the spacy library for my triples extraction as well as knowledge graph for better
view and understanding. for the second part of the ICP, the nltk wordnet library was provided and required for the 
tasks demanded so i basically just ran the codes for each lexical relation

**OBJECTIVE**
The objective of this ICP is to perform triple information extraction using any python library and
also perform lexical relations like hyponym,hypernym,meronym,holonym and entailment using nltk
wordnet library.

**What I learned in this ICP**

In this ICP, I Learned the difference between information retrieval and information extraction
since the assignment was focusing on information extraction,specifically triples; i learned how we can use
CORENLP api as well as python libraries to achieve this task. i understood the concept behind triple
which has to do with the object,subject and predicate and also how to plot a knowledge graph. a knowledge
graph is another way of storing data that resulted from information extraction. Lastly i learned
how to use wordnet and lexical relations and their meanings

**summary explanation of code for triplet extraction**
I started by importing  dependencies
For each sentence, used spaCy to figure out what kind of word is every word in that sentence: is it a subject, an object, a predicate and so on
Use the information obtained form previous step to figure out where in the triple we should put a word
Finally build the triples
last step i build and showed the knowledge graph
I discovered that it is likely that i might not obtain one graph , but several, disconnected graphs of various size and this can be because of the

**CHALLENGES FACED**
for this ICP, i faced challenges during triple extraction as the first code i used would produce
the results for some sentences and ignore others but i was able to do more research and improved my 
code to be able to define the object,subject and predicate in each of my sentences


LINK TO VIDEO PRESENTATION

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c950ff3a-93b4-427e-88ac-acca003ca586