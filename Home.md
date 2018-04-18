Welcome to the SpareX-cbr-model wiki!
#This wiki page contains information and questions about how SpareX project is modelled using the open source tool mycbr.

#Question
1. How will images be modeled in MYCBR and used in the project given that we cannot model a field for images using the open source tool. This question arises because images/pictures are a pertinent part in identification of spare parts.
<h3>
Possible solution: My proposal was to model images as strings with a field named Links(as in screenshots)
</h3>

2. Based on the already modeled fields provided, is this sufficient to build a case based retrieval engine. If so, should we consider populating the table with demo information and running calculations for similarity based comparison to find the best suited case for a particular query.
i.Based on your experience(Madame), what is the best model for defining the SMF in MyCBR

3. Based on your recommendation, using MYCBR to model the similarity calculation between each case base; What is the similarity value all about?? What is the best way to define this value for each attribute(e.g Spare part Model). 

4. This deals with the second part of the project in which we have to register a users query results and notify the user of possible availability via SMS. In doing this, which looks practical from user stand point; process is done automatically or have the users signup to this feature??

<h3>Shallow thoughts:</h3>
Should we also save each query placed by the user so that we can in future, provide reports of what users search the most(this could be some sort of information gathering from the very start since in future, we could look at case adaptation and retention even).


