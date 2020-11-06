## 📊 Dataset
The dataset we use for this assignment comes from the RDW. The Dutch government institute that registers vehicle data. In addition to this vehicle data, there is also a lot of data about parking available in the dataset. This includes data about (the number of) parking garages, the facilities of parking spaces for electric cars and disabled people, the type of parking space (paid, carpool, P+R, etc.) and the locations of these spaces. 

→ View all the RDW datasets [here](https://opendata.rdw.nl/en/browse).
<br><br>

**Interesting RDW Parking datasets:**
<br>


| Dataset name   |      Data inside      |
|----------|-------------|
| [Specificaties Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) |  Data about the first opening date of a parking facility, parking capacity, charging point capacity, disabled access and maximum height for vehicles to enter. **Unique ID:** AreaId |
| [Betaalmethode gebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-BETAALMETHODE-GEBIED/r3rs-ibz5) |  Data about payment methods that each parking facility has and if payment is at the exit or at a paystation.  **Unique ID:** AreaId |  
| [GEO Carpool](https://opendata.rdw.nl/Parkeren/GEO-Carpool/9c54-cmfx) |  Specific data about carpool locations, such as coordinates, name, opening date, number of parking spaces, number of charging points, accessibility and maximum height. **Unique ID:** AreaId |
| [Gebruiksdoel](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBRUIKSDOEL/qidm-7mkf) |  Data about the usage of a parking location, for example if it's paid parking, garage parking or parking for permit holders. **Unique ID:** (no unique id) |  
| [GEO PenR](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIEDSBEHEERDER/2uc2-nnv3) |  Specific data about Park and Ride (P+R) locations, such as coordinates, name and opening date. **Unique ID:** AreaId |   
| [Gebiedsbeheerder](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIEDSBEHEERDER/2uc2-nnv3) |  Data about the owner of a parking facility. With this, it might be possible to know if a parking facility is owned by a municipality or a commercial organization.  **Unique ID:** AreaManagerId |   

<br>

**Interesting RDW Car datasets:**
<br>


| Dataset name   |      Data inside      |
|----------|-------------|
| [Gekentekende voertuigen](https://opendata.rdw.nl/Voertuigen/Open-Data-RDW-Gekentekende_voertuigen_brandstof/8ys7-d773) |  Information about all licensed cars in the Netherlands. Type of fuel used, fuel usage and CO2 emission. **Unique ID:** Kenteken |
| [Elektrische voertuigen](https://opendata.rdw.nl/Voertuigen/Elektrische-voertuigen/w4rt-e856) |  Data about electric vehicles. Type of vehicle, brand, color, specs, registered as a taxi, insured.  **Unique ID:** Kenteken |  
 

<br>

## 🔎 First exploration
As an exploration of a possible concept, I first started with my fellow students from my Support Group to find out which datasets actually exist and which data is contained inside it. Based on these first insights, we as a team created a mind map around the topic "The car in the city" (read more in the [debriefing](https://github.com/lars-ruijs/functional-programming/wiki/Debriefing)). In this mind map we have mapped topics such as congestion, environmental pollution, accessibility, parking fees and availability of parking spaces.   

**The team mindmap:**
![De auto in de stad - New frame](https://user-images.githubusercontent.com/60745347/97201149-691c1e00-17b2-11eb-9295-4858c8c7882c.jpg)

After making this mind map, we discussed the results as a team and started individually with drawing up possible research questions. Below are the questions I initially thought of. 

**Possible research questions:**
1. In which city are you most likely to be able to charge your electric car? 
2. Are parking locations with charging points more expensive than locations without? 
3. Which municipality can earn the most from parking? 
4. Are parking spaces of commercial companies on average more expensive than those of municipalities? 
5. At what moments is parking suddenly much more expensive than the rest of the year? 
6. Do P+R parking spaces at stations attract more train passengers? 
7. Can disabled people still park close to a city?

The downside to the questions I initially thought of was that they were not easy to answer with the RDW's datasets. The data was often in different datasets that are not easy to link. That is why I drew up a new research question. 

<br>

## ✨ New Research question
The original research question I had, was not good. So I now have a new research question, including some sub-questions:
<br> <br>
**How are Park & Ride locations distributed across the Netherlands?**
- How far are the P+R locations from the city center?
- Which municipality has the most P+R locations?
- What are the largest P+R locations in the Netherlands?
- Do the P+R locations offer facilities for the disabled?
- Are the number of P+R locations in the Netherlands increasing?
- Which P+R locations offer a connection to a train station?

**Concept:**
<br>
Read more about my concept and the data that I use at my [README page](https://github.com/lars-ruijs/functional-programming#-concept). 