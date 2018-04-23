Welcome to the SpareX-cbr-model wiki!
#This wiki page contains information and questions about how SpareX project is modelled using the open source tool mycbr.

#Question
1. How will images be modeled in MYCBR and used in the project given that we cannot model a field for images using the open source tool. This question arises because images/pictures are a pertinent part in identification of spare parts.
<h3>
Possible solution: My proposal was to model images as strings with a field named Links(as in screenshots)
</h3>

2. Based on the already modeled fields provided, is this sufficient to build a case based retrieval engine. If So, should We consider populating the table with demo information and running calculations for similarity based comparison to find the best suited case for a particular query.

<img src="https://github.com/Ebaneck/SpareX-cbr-model/blob/master/screenshots/SMF%20definition.png?raw=true" />

<br>
<br>


#We have gone ahead to do some simulations with test data. We are sharing it here so that You can make suggestions based on the existing. 
<img src="https://github.com/Ebaneck/SpareX-cbr-model/blob/master/screenshots/query.png?raw=true" />

<br>



'We want to be clear about the definition of the Similarity Function and it's application so'

i. Madame, what is the best model for defining the similarity function (SMF) in MyCBR? And how strict should We consider this value in the design of the application. We have gone ahead to design and implement similarity case based search using MyCBR API and need help in defining what is considered a proper search result.


<img src="https://github.com/Ebaneck/SpareX-cbr-model/blob/master/screenshots/sample%20query.png?raw=true" />


3. Finally, can you clarify Your position on search categorization because We have a working model and think We can enhance it more.

<img src="https://github.com/Ebaneck/SpareX-cbr-model/blob/master/screenshots/filter%20page.png?raw=true" />

<h3>Shallow thoughts:</h3>
Should we also save each query placed by the user so that we can in future, provide reports of what users search the most(this could be some sort of information gathering from the very start since in future, we could look at case adaptation and retention even).


