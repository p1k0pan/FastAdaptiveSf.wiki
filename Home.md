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

_People want to see stuff about things they like_. We can see aspects of this generic statement on a daily basis, but in today´s online environment it feels more apparent than ever. There are vast amounts of information hidden within the dense jungle that is the internet. It is difficult and time consuming to find content which seems relevant or interesting to oneself. Furthermore, even when this task has been completed successfully and content like for example an intriguing article has been found, it might still be overwhelming with its sheer quantity of more or less irrelevant information. In this next step, a person would like to read the article and focus on desirable sections, especially when they want to focus not necessarily on obtaining a complete understanding of it, but on interesting segments only. <br />
The Adaptive Storyfinder aims to facilitate the process and assist people when they: <br />
- are trying to discover new information that they actually care about _or_ <br />
- are trying to orientate themselves within an article and would like to be made aware of potentially interesting parts of it. <br /> <br />


The objective of the Adaptive Storyfinder is to address these use cases by suggesting reading material which matches the preferences of a specific person and by finding interesting paragraphs of an article according to these preferences.
This can be achieved by taking the peoples online activity into account. In the scope of this project, the internet is represented by a database of [Medium](https://medium.com/) articles. The system realizes the objectives with the help of a Machine Learning model. 
It can provide a user preference-oriented re-ranking of a search query´s results given by said user to better resonate with each user´s interest. The same approach can be utilized to highlight relevant paragraphs of an article. <br /> 
Overall the goal of this project is to create a more enjoyable experience and increase the general satisfaction when trying to discover and locate new interesting information. <br /> 




<a name="how-does-it-work"></a>
## How does it work?
This section will display the core functionality of the Adaptive Storyfinder and elaborate how the system works.

### Technology

**Backend**:
- _FastAPI_
- _Docker_
- Mainly _PyTorch_ for the Machine Learning (partly _Tensorflow_) + _HuggingFace_

**Frontend**:
- _Vue.js_ with the Frameworks: _Vuetify_, _BootstrapVue_ and _PrimeVue_
- Chrome Extension with classic _HTML_ and _CSS_ + _JavaScript_



### Database
The original database can be found [here]. We use this [Medium](https://medium.com/) database, because it is quite comprehensive and has a good degree completeness compared to others which makes it better to work with. In the early days of the project we worked with a [WikiHow](https://www.wikihow.com/Main-Page) database, that however turned out to be a lot more limiting for several aspects of the current functionality. Generally, the Medium articles seem more interesting for the users, because they have a less linear structure and feature multi media articles which differ vastly in appearance and content. <br />
In the scope of this project is has been cleaned to fit the purpose of the system and modified by appending newly generated topics to all of the remaining articles. The final version contains a little more than 150.000 medium articles. More concretely, the database stores the title, the authors, the original tags of an article, the newly generated topics/tags, the date of upload, the link to the real medium article website and the plain text.

### Architecture

The image below displays a simplified rough outline of the system architecture. <br />

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/architecture.png|alt=architecture]]

Fundamentally, there is a cleaned and modified **database** of Medium articles which is being used by operations of the Backend. The **Backend** is realized with FastAPI and Python, but it also includes Machine Learning models via HuggingFace. <br />
The Backend in a broad sense deals with the realization of all of the core features. This includes User Management, the management and usage of user histories/ website collections, the Re-ranking process, the topic recommendation and the highlighting of paragraphs. <br />
All of these features can be accessed by a user via two different user interface outlets in the Frontend which therefore communicates the Backend through endpoints. The **Website** is realized with Vue and allows for user login and user registration, user preference-oriented re-ranking of search query results, topic recommendations and the upload of websites which make up a big part of the user preference profiles. The **Plugin** is a Chrome Extension and allows for user login, user registration and the automatic upload of a browser history as well as the highlighting of paragraphs. <br />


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

In section is about providing insights into the timeline of the project. This includes the past milestones, limitations of the current state of the prototype and possible additions in the future. <br />


### Milestones
[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/milestones.png|alt=milestones]]

- when and who:: milestones overall + who did what
- talk about how the project went from our perspective





### Limitations
First of all, the dataset is quite limiting in its size and purpose. 
Pipeline
Scale of the dataset
Re-Rank weights trade-offs 
User-article topic match score is less convincing due to topic sparsity of articles
Topic Model
Not very accurate to assign a topic
Plugin 
Paragraphs-article similarity is insufficient to suggest interesting paragraphs to user



Many result could not match the query perfectly
Ideally it would not mess with result when query is nothing related to history, but show proper result when then are related
Plugin: because the the similarity score is too low due to paragraph’s size is too small to extract informations 


Pipeline:
Limited amount of articles, which has an impact on the variance of possible query search results → Our dataset is quite small
Weight for the individual scores to make up the final search result list of candidates is determined by us and quite random → but we feel like it enhances the algorithm
Websites mostly have around 1-2 topics → (when 4 topics leads to 4 non-zero values for this vektor) → topic vektor of websites which we use for re-ranking is extremely sparse (but we also used a low weight for this)


Topic model: 
Because of a 250 words limitation of the ML model, we have to split most website texts into multiple parts and every one gets its own topics
→ combine these topics of the subparts and the just take the topics with the highest calculated score for the website



Plugin highlight similarity 
longer paragraphs tend to be recommended fewer, because the the similarity score can be quite low 
→ short and precise headers f.E. tend to contain a lot of buzzwords
generally many paragraphs seems to calculate quite a low score






### Outlook

Include other sources of information beyond the medium dataset
→ expand dataset with more sources

Generate AI Images for articles

Implement user/ data privacy or at least inform the users about the scope of data usage
