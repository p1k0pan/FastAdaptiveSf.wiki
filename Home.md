This is the Github Documentation of the Adaptive Storyfinder Project made by Jingheng Pan, Adrian Lindloff and Lijunnan Bai under the supervision of Xintong Wang from the _Language Technology Group_ of the **University of Hamburg**. <br /> The project is part of the course **Web Interfaces for Language Processing Systems** during the summer semester 2023. <br /> <br />

This page aims to present the project and report on its status and functionality. The [Getting Started](1.-Getting-Started) page contains a step by step guide on how to deploy the project. <br /> <br />

1. [**What is the Adaptive Storyfinder Project?**](#what-is-the-adaptive-storyfinder-project)
2. [**Why does the Adaptive Storyfinder exist?**](#why-does-the-adaptive-storyfinder-exist)
3. [**How does it work?**](#how-does-it-work)
4. [**How did the project go?**](#how-did-the-project-go)





<a name="what-is-the-adaptive-storyfinder-project"></a>
## What is the Adaptive Storyfinder Project?
The Adaptive Storyfinder is a personalized content recommendation system which leverages user preferences to fit their needs when looking for new information. In a more literal sense, the system assists in finding new stories in the form of articles. The term adaptive is used for describing the system, because different users will receive different information, tailored to their individual interests. The project was inspiried by the [Storyfinder](https://uhh-lt.github.io/storyfinder/) by Steffen Remus et al. <br />


<a name="why-does-the-adaptive-storyfinder-exist"></a>
## Why does the Adaptive Storyfinder exist?

_People want to see stuff about things that they like_. We can see aspects of this generic statement on a daily basis, but in today´s online environment it feels more apparent than ever. There are vast amounts of information hidden within the dense jungle that is the internet. It is difficult and time consuming to find content which seems relevant or interesting to oneself. Furthermore, even when this task has been completed successfully and content like for example an intriguing article has been found, it might still be overwhelming with its sheer quantity of more or less irrelevant information. In this next step, a person would like to read the article and focus on desirable sections, especially when they want to focus not necessarily on obtaining a complete understanding of it, but on interesting segments only. <br />

The Adaptive Storyfinder aims to facilitate the process and assist people when they: <br />
- are trying to discover new information that they actually care about _or_ <br />
- are trying to orientate themselves within an article and would like to be made aware of potentially interesting parts of it_._ <br /> <br />


The objective of the Adaptive Storyfinder is to address these use cases by suggesting reading material which matches the preferences of a specific person and by finding interesting paragraphs of an article according to these preferences.
This can be achieved by taking the peoples online activity into account. In the scope of this project, the internet is represented by a database of [medium](https://medium.com/) articles. The system realizes the objectives with the help of a Machine Learning model. 
It can provide a user preference-oriented re-ranking of a search query given by said user to better resonate with each user´s interest. The same approach can be utilized to highlight relevant paragraphs of an article. <br /> 
Overall the goal of this project is to create a more enjoyable experience and increase the general satisfaction when trying to discover and locate new interesting information. <br /> 




<a name="how-does-it-work"></a>
## How does it work?
This section will display the core functionality of the Adaptive Storyfinder and elaborate how the system works.

### Technology

### Database

### Architecture

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/architecture.png|alt=architecture]]

### Core functionality 
The system shall facilitate the discovery of new, user-specific and therefore meaningful content. The so called [**History feature**](#history-feature) allows users to upload a list of websites which they previously visited or like in general, which allows us to assess their preferences. The [**Topic feature**](#topic-feature) includes generating topics for websites and articles which enables users to browse for similar articles, but also helps strengthen the generated user preference profile. Aspects of both of these features can be found in the [**Search feature**](#search-feature), where the system responds to a user search query by displaying a re-ranked list of articles which aims to mirror the preferences of said user. Finally, the [**Plugin feature**](#plugin-feature) represents a separate Chrome Extension which highlights paragraphs of medium websites that could be especially interesting according to a users preferences. <br /> <br />
You can view a list of the important endpoints regarding the features [here](2.-Backend-Functionality). <br />

<a name="history-feature"></a>
#### History feature

<a name="topic-feature"></a>
#### Topic feature

<a name="search-feature"></a>
#### Search feature

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/sentence-transformers.png|alt=sentence-transformers]]

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/ideally-previous-schema.png|alt=ideally-previous-schema]]
[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/real-previous-schema.png|alt=real-previous-schema]]

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/optimized-schema.png|alt=optimized-schema]]
[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/user-article-topic-match-score.png|alt=user-article-topic-match-score]]
[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/history-article-similarity.png|alt=history-article-similarity]]


<a name="plugin-feature"></a>
#### Plugin



#### Authentication
Lastly, another minor but very important feature is the authentication of users based on JWT. Both the website and the plugin have a login and a register functionality.

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/login.png|alt=login]]


<a name="how-did-the-project-go"></a>
## <span style="color: black;">How did the project go?</span>
- talk about how the project went from our perspective
- when and who:: milestones overall + who did what
- Limitations
- outlook