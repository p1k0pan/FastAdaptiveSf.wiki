This is the Github Documentation of the Adaptive Storyfinder Project made by Jingheng Pan, Adrian Lindloff and Lijunnan Bai under the supervision of Xintong Wang from the _Language Technology Group_ of the **University of Hamburg**. <br /> The project is part of the course **Web Interfaces for Language Processing Systems** during the summer semester 2023. <br /> <br />

This page aims to present the project and report on its status and functionality. The [Getting Started](1.-Getting-Started) page contains a step by step guide on how to deploy the project. <br /> <br />

1. [**What is the Adaptive Storyfinder Project?**](#what-is-the-adaptive-storyfinder-project)
2. [**Why does the Adaptive Storyfinder exist?**](#why-does-the-adaptive-storyfinder-exist)
3. [**How does it work?**](#how-does-it-work)
4. [**How did the project go?**](#how-did-the-project-go)



<a name="what-is-the-adaptive-storyfinder-project"></a>
## What is the Adaptive Storyfinder Project?
The Adaptive Storyfinder is a personalized content recommendation system which leverages user preferences to fit their needs when looking for new information. In a more literal sense, the system assists in finding new stories in the form of articles. <br /> The term adaptive is used for describing the system, because different users will receive different information, tailored to their individual interests. The project was inspiried by the [Storyfinder](https://uhh-lt.github.io/storyfinder/) by Steffen Remus et al. <br />


<a name="why-does-the-adaptive-storyfinder-exist"></a>
## Why does the Adaptive Storyfinder exist?

_People want to see stuff about things they like_. We can see aspects of this generic statement on a daily basis, but in today´s online environment it feels more apparent than ever. There are vast amounts of information hidden within the dense jungle that is the internet. It is difficult and time consuming to find content which seems relevant or interesting to oneself. Furthermore, even when this task has been completed successfully and content like for example an intriguing article has been found, it might still be overwhelming with its sheer quantity of more or less irrelevant information. In this next step, a person would like to read the article and focus on desirable sections, especially when they want to focus not necessarily on obtaining <br /> a complete understanding of it, but rather on interesting segments only. <br />
The Adaptive Storyfinder aims to facilitate the process and assist people when they: <br />
- are trying to discover new information that they actually care about _or_ <br />
- are trying to orientate themselves within the content of an article and would like to be made aware of potentially interesting parts of it. <br /> <br />


The objective of the Adaptive Storyfinder is to address these use cases by suggesting reading material which matches the preferences of a specific person and by finding interesting paragraphs of an article according to these preferences.
This can be achieved by taking the peoples online activity into account. In the scope of this project, the internet is represented by a dataset of [Medium](https://medium.com/) articles. The system realizes the objectives with the help of a Machine Learning model. 
It can provide a user preference-oriented re-ranking of a search query´s results given by said user to better resonate with each user´s interests. <br /> The same approach can be utilized to highlight relevant paragraphs of an article. <br /> 
Overall the goal of this project is to create a more enjoyable experience and increase the general satisfaction when trying to discover and locate new interesting information. <br /> 




<a name="how-does-it-work"></a>
## How does it work?
This section will display the core functionality of the Adaptive Storyfinder and elaborate how the system works.

### Technology

We use the following core technologies in this project: <br /> 

**Backend**:
- _FastAPI_
- _Docker_
- Mainly _PyTorch_ for the Machine Learning (partly _Tensorflow_) + _HuggingFace_

**Frontend**:
- _Vue.js_ with the Frameworks: _Vuetify_, _BootstrapVue_ and _PrimeVue_
- Google Chrome extension with classic _HTML_ and _CSS_ + _JavaScript_

We chose all of them because we either have some experiences with them (_PyTorch_ and _Vue.js_), someone in the course recommended them to us directly or indirectly (_FastAPI_), we need them in order to accomplish a project feature (_Tensorflow_) or they are simply incredibly useful and cannot be omitted for any good reason (_Docker_ and _HuggingFace_). We use _HuggingFace_ to store the re-ranking model and the modified dataset. <br />

<br />

### Dataset
The original dataset can be found [here](https://www.kaggle.com/datasets/dorianlazar/medium-articles-dataset ). We use this [Medium](https://medium.com/) dataset, because it is quite comprehensive and has a good degree of completeness compared to others which makes it better to work with. In the early days of the project we worked with a [WikiHow](https://www.wikihow.com/Main-Page) dataset, which turned out to be a lot more limiting for several aspects of the current functionality. Generally, the Medium articles also seem more interesting for the users, because they have a less linear structure and feature multi media articles which differ vastly in appearance and content. <br />
In the scope of this project the dataset has been cleaned to fit the purpose of the system and modified further by appending newly generated topics to all of the remaining articles. The final version contains a little more than 150.000 Medium articles. <br /> More specifically, the dataset stores the title, the authors, the original tags of an article, the newly generated topics/tags, the date of upload, the link to the real Medium article and the plain text of the article.


<br />

### Architecture

The image below displays a simplified rough outline of the system architecture. <br />

<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/architecture.png" alt="architecture" width="600">
</p>

Fundamentally, there is a cleaned and modified **dataset** of Medium articles which is being used by operations of the backend. The **backend** is realized with FastAPI and Python, but it also includes Machine Learning models via HuggingFace. <br />
The backend in a broad sense deals with the realization of the functionality of all the core features. This includes user management, the management and usage of user histories/ website collections, the re-ranking process, the topic recommendation and the highlighting of paragraphs. <br />
These features can be accessed by a user via two different user interface outlets in the frontend which communicate with the backend through API endpoints. The **website** is realized with Vue.js and allows for user login and user registration, user preference-oriented re-ranking of search query results, topic recommendations and the upload of websites which make up a big part of the user preference profiles. The **plugin** is a Google Chrome extension and allows for user login, user registration and the automatic upload of a browser history as well as the highlighting of paragraphs. <br />


<br />

### Core functionality 
The system shall facilitate the discovery of new, user-specific and therefore meaningful content. The so called [**History feature**](#history-feature) allows users to upload a list of websites that they previously visited or like in general, which allows us to assess their preferences. The [**Topic feature**](#topic-feature) includes generating topics for websites and articles which enables users to discover similar articles, but also helps strengthen the generated user preference profiles. Aspects of both of these features can be found in the [**Search feature**](#search-feature), where the system responds to a user search query by displaying a re-ranked list of articles which aims to mirror the preferences of said user. Finally, the [**Plugin feature**](#plugin-feature) represents a separate Google Chrome extension which highlights paragraphs of Medium websites that could be especially interesting according to a users preferences. <br /> <br />
You can view a list of the important API endpoints regarding the features [here](2.-Backend-Functionality). <br /> <br />

The image below displays the homepage of the website. The center of the homepage displays the topic recommendations. <br /> It also contains a navigation bar with the login or logout functionality, a search bar to enter a query and explore its re-ranked results and buttons to upload a user preference as a history of websites or to see all of the histories of a user which are stored by the system. Clicking on the "Adaptive Storyfinder" title text redirects the user back to the default homepage view.
 
[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/homepage.jpg|alt=homepage]]


<a name="history-feature"></a>
#### History feature

We leverage the user history or a selection of interesting websites to create user preference profiles. Users can upload such a history which is then cleaned to remove websites which are not relevant to build these profiles such as URLs that point to a browser's settings. <br />
There are three different ways on how to upload these information to our server: <br />
- In the plugin, the Google Chrome browser history can be uploaded automatically with a variable time period. <br />
- It can also be uploaded as a separate file containing the URLs. <br />
- The last approach is to upload specific website URLs directly via a textbox. You can see this one in the image below. This approach allows users to engineer their preferences exactly how they want them to be. 

<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/upload.png" alt="upload" width="360">
</p>

Apart from uploading these histories it became an important objective of us to give the users more control of these often quite personal information. This idea came pretty late in the project, because we became increasingly aware of the privacy concerns of the system (which would be crucial in the real, unfiltered internet) and it enables a user to view all of its uploaded histories. As you can see below, they are grouped by the upload date of a history. Every one of these uploads for each date can be expanded to view the individual URLs. Multiple history uploads for the same date will be combined. Single URLs or the whole history for a day can both be deleted by the user. <br /> <br />

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/history_management.jpg|alt=history_management]]



<a name="topic-feature"></a>
#### Topic feature

We generate new, more meaningful topics for websites which can then be used to enhance the exploration aspect of the system.
To do this, we use a Bert-based pre-trained model for news category classification of 42 categories/ topics (from which we excluded a few which are too specific or unfitting). The original model to generate the topics can be found [here](https://huggingface.co/Yueh-Huan/news-category-classification-distilbert?text=Antibiotic+Residuals+Are+Still+Everywhere+Antibacterial+Chemicals+Are+Not+Just+in+Hand+Washes%2C+But+They%5C%27re+Everywhere+In+The+U.S.+Despite+the+fact+that+most+of+the+chemicals+used+in+washing+machines+and+other+surfaces+are+now+banned+from+the+market%2C+anti-antibiotic+activists+still+have+a+long+way+to+go+before+they+can+actually+get+rid+of+these+harmful+chemicals.+For+example%2C+scientists+at+Harvard+and+Oregon+have+demonstrated+that+%22triclos). <br />
First of all, we generate these topics for all of the Medium articles of the cleaned dataset using some tricks to make it more accurate (see [limitations](#limitations) section). This was done with the _topic.py_ in the _experiments_ folder and allows the system to display these topics when searching for articles. The image below shows the most popular topics of the search results of an exemplary query. Thanks to this feature the articles of the search results can also be sorted according to their topics.

<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/top_topics.png" alt="top_topics" width="360">
</p>

The feature is furthermore used to enhance the re-ranking algorithm and the user preferences by applying the topic generation to the search result candidates and the websites of an uploaded user history. The latter can be utilized to show a selection of articles that specifically matches the topics which seem the most interesting to a user based on the uploaded histories. We use this to show some random articles of other topics as well, which are not related to a user, but can still be a useful exploration tool, most definitely when there is no user logged in in the first place. We call this feature "topic recommendation", because it recommends articles of the dataset belonging to a certain topic or articles which might match the users interest. The frontend realization of this feature can be seen below.

<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/topic_recommendation.jpg" alt="topic_recommendation" width="960">

Usually we would display random topics in this section (except for the user specific articles), however when the server is deployed locally, it takes way too much time to generate a large selection of different topic recommendations with random articles every time it is being started up. This is why we limit the available topics to "TECH" and "WELLNESS" which allows the server to load them reasonably fast. In conclusion the topic recommendation section currently always displays random articles for these two topics which change every time the server starts. In addition, when a user is logged in, a selection of articles which relate to the users preferences will be shown. <br />



<a name="search-feature"></a>
#### Search feature

The search feature contains the original idea of re-ranking search results from a query according to a users preferences. <br /> It should display the most interesting articles at the top. As you can see in the image below, there are also some articles on the right side of the screen. This is because the re-ranking algorithm calculates a score for each of the result candidates/ hits. <br /> While the highest scoring articles are being displayed in the first entries of the middle section, below a certain threshold score, the remaining articles are simply too different and have scores so low that they can no longer be considered close relatives. The first of these very vaguely related articles will be shown at the right side, while the rest of these remaining articles, the worst ranking ones, are still present in the middle section, but they are not displayed initially. These least relevant articles at the end of the middle results list are separated from the most relevant results by a button that must be clicked to load them.

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/search_results.jpg|alt=search_results]]

<br /> <br /> <br />

---

**The following section will explain how the re-ranking works in more detail:** <br /> <br />

First of all the concept of Bi-Encoders and Cross-Encoders should be understood. <br />



<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/sentence-transformers.png" alt="sentence-transformers" width="600">
</p>


The Bi-Encoder is the common way to calculate this similarity. We pass two sentences independently to obtain their own embeddings and then perform a cosine similarity calculation with these two embeddings.

The Cross-Encoder treats two sentences as one pair and passes this pair to a BERT model. With help of a classifier this results in a possibility of how similar the two sentences are.

Cross-Encoders generally achieve a higher performance than Bi-Encoders, however they do not scale well for large datasets, because they require the mentioned sentence pairs. Our idea is to use a Bi-Encoder to find a given amount of candidates and then apply a Cross-Encoder as a "re-ranker" by combining candidates and the query as pairs to find the most relevant search results. <br /> <br />

---

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/ideally-previous-schema.png|alt=ideally-previous-schema]]


In the displayed schema, we have a query and a dataset. The Bi-Encoder is used to calculate a cosine similarity with the query and the dataset entries which leads to the first candidates/ hits. Then we combine the query and these first calculated re-ranking candidates as pairs to apply the Cross-Encoder. This is the ideal schema the way we thought about it at first.

Afterwards, we try to integrate the user history to further affect the newly calculated re-ranking candidates, so the final result indicates which candidates are the most relevant to the user's interests. <br /> <br />

---

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/real-previous-schema.png|alt=real-previous-schema]]

In reality we implemented a schema like this. It’s actually integrating the user history into the first calculated candidates, so the newly calculated re-ranking candidates by the Cross-Encoder are just omitted for this.

In this case, the results effectively pretty much ignore the relevance between the query and history websites which then leads to certain problems. For example, when the user has a lot of websites in the uploaded histories about health-related information, but now the user really wants to search for something unrelated to health. This could for instance be the term "apple machine", in order to find articles about the technology company and not about the healthy fruit. With this schema, the technology-related candidates would not stand a chance in the final re-ranked results against the healthy fruit-related candidates which are a lot more likely to take the higher ranks even in this case. <br /> <br />

---

<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/optimized-schema.png" alt="optimized-schema" width="600">
</p>

In the optimized version (which is currently in use), we decided to consider the re-ranking score, the history-article similarity and the so called user-article topic match score and get the final result by adding them up with individual weights. The newly introduced user-article topic match score is used to indicate how the users topic preferences match an article candidates topics. The next part explains how the history-article similarity score and the user-article topic match score are calculated. <br /> <br />

---

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/user-article-topic-match-score.png|alt=user-article-topic-match-score]]

For the user-article topic match score, we calculate the occurrence ratio of topics for a user based on the users visited websites and multiply it with the occurrences of topics for the candidate articles. We basically have 42 values for the occurrence ratio (because there is a maximum amount of 42 different topics generated by the topic model) and multiply them with every topic occurrence for the candidate articles. <br /> <br />

[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/history-article-similarity.png|alt=history-article-similarity]]

For the history-article score, we calculate the similarity between history websites and candidate articles. An example is shown in the image above where we can see 30 history entries and 10 result candidates. Each candidate performs a similarity calculation with every history website which results in each candidate article having an average similarity score with the 30 history entries. <br /> <br />

---

<a name="plugin-feature"></a>
#### Plugin

The purpose of the plugin is to provide visibly highlighted sections to the users by injecting them to a website. The highlighted paragraphs are meant to be especially interesting to a specific user according to the users preferences. This can be achieved with the same model that we use for the re-ranking. First of all, embeddings of all of the paragraphs of a website are created which can then be compared to the user preferences. It works like a downsized version of the re-ranking process. A threshold for the calculated similarity score decides which paragraphs get highlighted. The highlighting only works for Medium pages right now, as we could not figure out how to generically extract the page IDs for any website. <br />
The image below shows how the plugin looks like, when the highlighting feature is activated. It can be deactivated by just clicking on the highlighting button in the center. Additionally, there is an icon button in the top left corner which allows a user to automatically upload the Google Chrome browser history for a selected time period.


<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/plugin_highlighting.jpg" alt="plugin_highlighting" width="300" height="400">
</p>


This screenshot contains one example of a paragraph, which is a headline in this case, being highlighted. Because the paragraph consist of the buzzwords: "apple", "fruit" and "benefits", the current users preferences might contain a lot of websites and articles related to healthy food and its benefits for the human body.


<p align="center">
<img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/highlight_example.jpg" alt="highlight_example" width="600">
</p>



#### Authentication
Lastly, another minor but very important feature is the authentication of users based on JWT (JSON Web Tokens). Both the website and the plugin have a login and a register functionality and an access or conditionally a refresh token is required to perform important actions with the backend. <br />
The first image below displays how the login page looks like for the plugin, while the second one shows the login page of the website.
The login page of the plugin also has a working "Remember me" button, because otherwise a login would be required again after pretty much every single click outside of the small plugin window. For the website we felt like this was not necessary, because it keeps running even when navigating to the outside. <br />

Login page of the extension: <br />
<p align="center">
    <img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/plugin_login.jpg" alt="plugin_login" width="300" height="400">
</p>

Login page of the website: <br />
 <img src="https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/login.png" alt="login">

As you can see there are social login options for both the website and the plugin, however we did not implement these since they are not relevant for this prototype and it made more sense for us to focus on other parts of the project. They still remain to be seen, because the user interface just looks a lot better this way. <br /> <br />


<a name="how-did-the-project-go"></a>
## <span style="color: black;">How did the project go?</span>

This section is about providing insights into the timeline of the project. This includes the past milestones, limitations of the current state of the prototype and possible additions for the future. <br /> 


### Milestones
[[https://github.com/p1k0pan/FastAdaptiveSf/blob/main/resources/images/milestones.png|alt=milestones]]

The image above shows the main milestones which we set ourselves for the midterm presentation and in the second half of the project for the final presentation. <br />
At first we were struggling to find actual approaches on how to proceed with the project. There were many different ideas and inspirations, but we just could not decide on the specific realization. However we were lucky to have the opportunity to act very freely regarding the direction of the project which allowed us to explore the ideas and decide on how we would like the project to look like. The goal of this project stayed the same throughout the timeline, but the realization changed quite a bit over time. Originally, the Adaptive Storyfinder started out with a focus on behavioral data like for example the reading duration of an article by a user. This however changed after the Project Plan Presentation when the direction shifted to content-based data such as the browsing history and the specific topics being discussed on its websites. <br />
Now, with the plans to realize the concept finalized, we started the preparation for the first working prototype by setting up a working environment with user management functionality based on JWT. We first tried to use Django for the backend and a dataset with WikiHow articles, this however changed to FastAPI for the backend and a Medium dataset quite quickly. With the goal in mind to have a first version of actual user preferences for the re-ranking of articles ready for the midterm presentation, we worked on the feature to upload a history file, then on crawling the websites for their text and on completing a schema to re-rank user query search results according to the users preferences. The state of the project for the midterm presentation contained these functionalities along with a basic user interface made with Vue.js. <br /> <br />

After the midterm presentation we had some exiting new features planned such as the plugin and the topic recommendation to encourage more exploration.
The topic feature was implemented to add new, more meaningful topics for our dataset articles. It is also used to refine the re-ranking algorithm and to further assist in building user preferences. We can utilize this to recommend articles which users might like depending on their favorite topics. <br /> As already implied, the re-ranking algorithm has been reworked between the midterm and final presentation. It changed in its structure and composition of elements, where new elements have been introduced in an effort to refine it. The plugin was the last major feature which we added to the system. It aims to generate and inject highlights for any Medium website/ article in the internet where the highlights should reflect a users preferences. The user can furthermore automatically upload the browser history to increase the usability. Finally, we polished the system and its features. This includes the user interface which changed quite a bit for pretty much every feature except for the authentication. <br />



<a name="limitations"></a>
### Limitations
First of all, the dataset is quite restricting in its size. Because of the limited amount of articles, the variance of possible query search results can be quite low. This sequentially has an impact on the re-ranking, because if the dataset does not contain fitting articles at all, the re-ranking of these irrelevant articles will still not lead to an interesting article at the top of the list. <br />
In the earlier section about the Search feature its mechanism for the re-ranking was explained in detail. For the optimized schema of the mechanism, we assigned three weights to the three main influencing scores which make up the final scores for the list of search result candidates/ hits. These weights for the individual scores are determined by us and therefore quite arbitrary. However, we tested different variations of the weights and feel like the current configuration enhances the overall <br /> re-ranking algorithm. <br /> 
Another related limitation lies within the so called "user-article topic match score" which is one of the mentioned three influencing scores and thus makes up a portion of the final re-ranking score. It considers generated topics for the candidate results, however usually websites only get around 1 or 2 topics assigned to them. The topic vector of a website is therefore quite sparse and does not contain a lot of information, which makes this score less relevant for the overall re-ranking score. <br /> We try to control its impact by keeping the weight small, which worked well so far. <br /> <br />

The model to generate the topics has some limitations as well. It can only generate topics for text segments with a maximum amount of 250 words. In an effort to make the assignment of topics more reliable, we split the text of the dataset websites into multiple parts of 250 words and every part gets its own topics generated for it. We then combine these topics of all the parts of a website and the just take the topics with the highest calculated score (with a maximum of 4 topics) for the website. <br /> In conclusion, the topic model will not always be very accurate and this method tries to assist in increasing this accuracy. <br /> <br />

Finally, the highlighting functionality of the plugin has some problems with its accuracy too. The "Paragraphs-article similarity" is insufficient to consistently suggest interesting paragraphs for a users preferences. This score is extremely low most of the time, especially for longer paragraphs, which leads to very few recommended and highlighted paragraphs. Especially the long paragraphs tend to be highlighted less, because short and precise paragraphs like for example headlines usually contain a much higher density of important buzzwords which potentially match the users preferences. <br />



### Outlook

The project has multiple potential features which we find very interesting or useful, but could not be realized within the timeline of the project. The most obvious one is to extend the dataset we use and build a dataset of articles/ websites which contains many different sources of information. It could furthermore be designed in a more dynamic manner to update itself with new entries in the future. This would greatly increases the possibilities for exploration. <br />
Another addition we find quite intriguing is to use a Machine Learning model to generate thumbnails or other images for the articles. This seems especially useful when the thumbnail is missing or not compatible anymore. <br />
A feature which we almost implemented is a summary function which uses another Machine Learning model to create summaries of the articles in our dataset and display them when requested by a user. We briefly tried a summary model which another work group of this course used, however we could not successfully integrate it into our system. We thought about using the well known model ChatGPT for a while, but were uncertain about the license requirements and therefore decided to not focus on this feature any longer. <br />
There are a lot more possible features to name here, however the last one which seems extremely important to us is the user and data privacy in general. This is not relevant currently, because the system is only meant to be a prototype, however in a real setting this would be of utmost importance. Since we deal with sensible data like a users history (despite the fact that it is a conscious decision by a user to upload the browser history), it would be very relevant to make sure this data is save within our system. A cheaper alternative is to inform the users extensively about the scope of data usage by the system. <br />

Overall there is a lot of material regarding this project to expand on and the future is not yet decided. Working on this project was an insightful learning experience for us and we had fun most of the time! <br />

