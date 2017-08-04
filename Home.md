Welcome to the hotel-app wiki!

## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
---

### App Design

#### Objective
The main objective of this app is to create a map kit view which displays all the hotels in a certain area, and displays the price of the hotel, without having to open each Hotel option. 

#### Audience
Anyone who travels and is looking for Hotels, and doesn't want to spend time opening each hotel to look at its price, location and rating.

#### Experience
As a normal user, I want to be able to browse hotels in an area at a glance, and be able to choose quickly, based on the location, price and rating of the hotel. I also want to bookmark hotels that I am looking into, if I can't reach a decision.

[Back to top ^](#)

---

### Technical

#### Screens
* Map screen, using Map Kit View. Will display hotels that are within the area that is displayed to the user on the map, with an option to redo the search in the new field if the view field changes. 
* Bookmark Screen, which displays only the Hotels that have been bookmarked by the user, to display hotels based on the user's preference, as opposed to other people's.

#### External services
* https://developers.google.com/hotels/hotel-prices

#### Views, View Controllers, and other Classes
* Views
  * Map Kit View
  * Table View
* View Controllers
  * Table View Controller
  * View Controller
* Other Classes
  * A class 'trip' to retrieve information, from the API and store it into the device, such as cost, location, etc.

#### Data models
* None

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_Finishing a Usable Build_
* 1 week to finish a usable build, ready to demo and showcase.

[Back to top ^](#)
