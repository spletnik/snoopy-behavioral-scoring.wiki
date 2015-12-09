#Configuration
## Required
Before Snoopy starts scoring visitors you first have to tweak some configuration to match your needs.

1. Matching site:
You have to select for which site your Snoopy scores visitors. For now only one website property tracking is available.

2. Matching goal:
Snoopy will start scoring only when specific goal is achieved. You can choose one or more goals as entry point to start .ing.

3. Cooling factor:
Cooling factor is number that tells you how fast visitors will loose their score.

Here is example simulation for factor 1.1

|Number of inactive days|Current penalty|Penalty since beginning|Visitor scores	|
|-----------------------|---------------|-----------------------|---------------|
|						|				|						|	100		  	|
|	1					|	1			|	1					|	99		  	|
|	2					|	1.1			|	2.1					|	97.9		|
|	3					|	1.21		|	3.31				|	96.69		|
|	4					|	1.331		|	4.641				|	95.359		|
|	5					|	1.4641		|	6.1051				|	93.8949		|
|	6					|	1.61051		|	7.71561				|	92.28439	|
|	7					|	1.771561	|	9.487171			|	90.512829	|
|	8					|	1.9487171	|	11.4358881			|	88.5641119	|
|	9					|	2.14358881	|	13.57947691			|	86.42052309	|
|	10					|	2.357947691	|	15.9374246			|	84.0625754	|

From the table you can see that on first inactive day you loose 1 point, 
on the  second inactive day you loose 1*factor point
on third inactive day you loose second_day*factor point etc.

Those configuration parameters are mandatory for Snoopy to score propperly. 

When you are finished with configuration you just need to put this comand as your cronjob and Snoopy will start to calculate your score (This will recalcualte score hourly):

**0 * * * * /piwik_root/console snoopybehavioralscoring:recalculate-score**

Additionally you can pipe log to file:

**0 * * * * /piwik_root/console snoopybehavioralscoring:recalculate-score >> /var/log/snoopy.log**

## Optional
- Enable console full debug

When running recalculate-score some additional info is printed, that could be usefull when debuging why score is not calculated properly.

- Campaign entry bonus

Bonus score that is added when visitor visits your webpage trough campaign (Google Analytics campaign parameters are set)
- Special URL's

URL;SCORE pairs that make some of your URL's worth more score points. 

For example:

http://example.com/contact;3

Here contact page is worth 3 points instead just one.