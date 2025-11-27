# **Folder & Package Structure**
````
app/
  java/com.example.ajilore.code/
    MainActivity.java
    ui/
      events/   EventsFragment.java
      history/  HistoryFragment.java
      inbox/    InboxFragment.java
      profile/  ProfileFragment.java
  res/
    layout/
      activity_main.xml
      fragment_events.xml
      fragment_history.xml
      fragment_inbox.xml
      fragment_profile.xml
    menu/
      menu_bottom_nav.xml
    navigation/
      nav_graph.xml
    drawable/
      ic_events.xml
      ic_history.xml
      ic_inbox.xml
      ic_profile.xml
````


***
## HOW TO CREATE A NEW PACKAGE
**Create packages via New → Package (not “Folder”).**

**Fragments go under com.example.ajilore.code.ui.<feature>.**

***


# GIT BRANCHING STRATEGY (MUST READ!)

**1. main branch**
* ✅ Always stable, production-ready code


* 🔒 Never commit directly here unless you're hotfixing something critical


* 🧪 Only merged from dev after testing


**2. dev branch**
* 🧩 Integration branch for all features


* 🛠️ This is where you merge team members’ feature branches


* 📋 Can be tested on emulators as a working build


* ✅ Only merge tested and reviewed PRs here


**3. Individual feature branches (e.g. precious, onami, divine,dinma,temi &kulnoor)**
* 🧪 You do all your work here (UI, logic, Firestore, etc.)


* 🔁 When you finish a task or user story, you make a Pull Request into dev


* 👀 Someone reviews it (at least one team member!)


* ✅ Once approved, it gets merged to dev



***


#How to Add Maps
* [How to get User Location](https://www.youtube.com/watch?v=XimcwP-OzFg)
* https://youtu.be/mbQd6frpC3g
* step by step on how to display the map: https://m.youtube.com/watch?v=pOKPQ8rYe6g



# How to Navigate Between Fragments (Helpful!)

* [Android Button Navigation View with Fragments and Navigation Components](https://www.youtube.com/watch?v=MWkplgwdY20)

- ## [Team Git Workflow SOP](https://github.com/CMPUT301F25quartz/quartz-events/wiki/Team-Git-Workflow-SOP)