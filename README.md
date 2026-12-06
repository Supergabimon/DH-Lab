# Assignment DH-Lab
Testfolder for my MA course

## Here I will share some brainstorm processes

I might found the database with which a want to work: slavevoyages.org 
I'm just not sure about my research question yet. Now I'll look into literature about the topic.

## 09.10.2026
The site slavevoyages has its database file in SPSS Format. A tool that we're not introduced in class. Could that be a problem? 
I have however worked in Uni Fribourg on SPSS for a statistic lecture but it has been a while an the tool was for free through that uni - hope UniBern also provides it..

## 28.10.2026
I'm checking out to work with SPSS files without using SPSS itself (because there's a paywall).
Alternative: JASP
Let's see

## 05.11.2026
Maybe I'll start by analysing the Database itself, before doing any visualization. What infromation was collected, in how much detail? Reasoning behind it? Historical context?

## 10.11.2026
I'll restrict myself only to one specific dataset from slavevoyages.org (is that site actually a digital scholarly edit?): I'll work with the "AfricanNamesDatabase" which is actually already available as a csv to download. I'll still open it with JASP for the moment, cause I don't want to have it installed for nothing LOL

Regarding the Database the website notes how it was collected: 
"African Origins Database
This database contains personal information of 91,491 Africans taken from captured slave ships or from African slave trading sites after 1807 as a result of the British navy's attempt to suppress the slave trade. It includes names, stature, sex/age category, country of origin, the name and database id of the slave vessel involved, year of arrival, and ports of embarkation and disembarkation. These variables may be searched on the African Origins Database page of the present site."
<https://www.slavevoyages.org/blog/african-origins/165>

There are many ppl who didn't make it to the Americas (according to the database). A big majority was shiped to Free Town from anothe place in Africa. I will focus only on the ppl that are registered as to have disembarked somewhere in the Americas. 

## 01.12.2026

The dataset I want to work with has over 67'000 rows. I have to filter and select. Like I mentioned before, I will filter out all the ppl that were disembarked in the african context itself. I want to work only with names of ppl who made it to the Americas. So all the rows that have "Freetown" as desimbarking port will be cleaned out. I'll use OpenRefine for this procedure. 

According to the website where I got my Dataset from (slavevoyages.org) the disembarkation ports which were still in Africa were the following:
- Freetown
- Sierra Leone, port unspecified
- St. Helena

All the disembarking ports listed above are gonna be filtered out from the dataset. My initial file however had no matches anyways besides Freetown. But Freetown was the majority of the cases. I eliminated mor around 57'000 rows. Now I'm left with 10'388. However there is a row which has no info about the disembarkation port. I'll clear that one out too. All the remaining disembarkation ports are in the Caribbean.

I tried geomapping with my filtered dataset: no success. 
Neither DARIAH-DE Geobrowser nor Palladio gave me an output...

Solution idea: Substitute the names of the ports with coordinates? or add coordinate collumns

## 05.12.2026

Looking for the coordinates of "Gallhinas" made me discover some interesting historical facts. 
https://en.wikipedia.org/wiki/Gallinas_River_(Sierra_Leone)#cite_note-4

## 06.12.2026

Looking for coordinates isn't as simple as I thought. Some places have changed name. Some places are aereas of rivers and mangrooves. Some instead are very clear and have memorials on it (for example "Bimbia"). Spanish Town is even on the shore??
