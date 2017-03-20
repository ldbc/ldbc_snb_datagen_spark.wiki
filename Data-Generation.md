The SNDG is based on the [S3G2 data generator](http://link.springer.com/chapter/10.1007%2F978-3-642-36727-4_11#page-1). The S3G2 (Scalable Structure-correlated Social Graph Generator) targets at modeling huge correlated directed labeled graphs. S3G2 and hence SNDG, use a graph model that is essentially a correlated property graph. The building blocks of the data generator are the use of property dictionaries, a simple subgraph generation process, and edge generation along correlation dimensions.

## Property Dictionaries

Values for each literal property are generated following a property dictionary model that is defined by i) a dictionary D, a ranking function R and a probability density function F.
Dictionary D is a fixed set of values (e.g., terms from DBPedia3 , GeoNames4 ). The ranking function R is
a bijection that assigns to each value in a dictionary a unique rank between 1 and |D|. The probability density function specifies how the data generator chooses values from dictionary D using the rank for each term in the dictionary. The idea to have a separate ranking and probability function is motivated by the need of generating correlated values: in particular, the ranking function is typically parameterized by some parameters: different parameter values result in different rankings. For example, in the case of a dictionary of property _firstName_, the popularity of first names, might depend on the _gender_, _country_ and _birthDate_ properties. Thus, the fact that the popularity of first names in different countries and times is different, is reflected by the different ranks produced by function R() over the full dictionary of names. The SNDG contains a dictionary for each literal property, as well as ranking functions for all literal properties. The list and description of the dictionaries used can be found [here](https://github.com/ldbc/ldbc_socialnet_bm/wiki/Dictionaries).

## Graph Generation

The figure below conceptually depicts the full data generation process.
The SNDG generates correlated and highly connected graph data by first creating the nodes of the graph and then creating the edges between the nodes. A degree distribution function is used to guide the edge generation process by determining the number of descendants that a node will have. It has been observed that in a number of real social networks, the amount of edges that start from a node, follows a power law distribution. Furthermore, the in real social networks, similar entities (people with similar interests or that studied at the same place) tend to be connected. Finally, people with a larger number of friends have a higher activity, and hence post more photos and comment to a larger number of posts. Hence, the SNDG generation process is designed to capture all these characteristics. 

![SNDG execution overview](https://raw.github.com/wiki/ldbc/ldbc_socialnet_bm/images/overview.jpg)

## Edge Generation

One of the key features of SNDG is the generation of edges though correlation dimensions. In real graphs, edges are not random but they arise driven mainly by the affinities between persons. A naive approach would be to compare each person to any other person in order to see if the two persons are similar and create an edge between them if so. These approach would lead to a quadratic computational cost on the number of persons of the graph and lead to inefficient data accesses due to a poor locality, so the generation algorithm would only be fast as long as the data fits in RAM (to avoid a random I/O access pattern). However, the use of data correlation provides a solution to this problem: the probability that two persons are connected is typically skewed with respect to some similarity between the persons. That is, for a person n and for a small set of persons that are somehow similar to it, there is a high connectivity probability, whereas for most other persons, this probability is quite low. This knowledge can be exploited by a data generator by identifying correlation dimensions.

Given a similarity function M(x) : n → [0, ∞] that gives a score to a person, with the characteristic that two similar persons will have similar scores, we can sort all the persons by function M and compare a person n against only the W neighboring persons in the sorted array. The consequence of this approach is that similar persons are grouped together, and consequently, the larger the distance between two persons indicates a monotonic increase in their similarity difference. In order to choose the persons to connect, SNDG uses a geometric probability distribution that provides a probability for picking persons to connect with that are between 1 and W positions apart in the similarity ranking. The advantage of this window shortcut is that after sorting the data, it allows SNDG to generate edges using a fully sequential access pattern that needs little RAM resources since it only buffers W persons.
Similarity functions and probability distribution functions over ranked distance drive what kind of persons
will be connected with an edge, not how many. As stated above, the number of friends of a person is determined by a power-law distribution. The edges that will be connected to a person n, are selected by
randomly picking the required number of edges according to the correlated probability distributions as discussed before. In the case that multiple correlations exist, another probability function is used to divide the intended number of edges between the various correlation dimensions. Thus, SNDG has a power-law distributed node degree, and a predictable (but not fixed) average split between the reasons for creating edges.
Another parameter that is taken into consideration when generating the graph is random dimension. Generating edges between the most similar nodes in all the correlation dimensions is very restrictive: unlikely connections in a social network that the data model would not explain or make plausible, will occur in practice. This random noise is introduced in the generated data by creating a special correlation dimension where a random function can be used as a similarity metric along with a uniform probability function.

## Entity Characteristics

### Person

* The value of a person’s identifier (id) is a unique number (integer) that is produced sequentially
(0 <= Person.id < number of total zeros)   
* The creationDate is a uniform random date between the generation parameters startYear and endYear.   
* The first name of a person (property firstName) is correlated with attributes locatedIn and gender.
For each location (country) we have a set of names obtained from the givennameByCountryBirth-
Place dictionary. First names are sorted by the name’s popularity: N 1, N 2, N 3, N 4, N 5, N 6,
where N 1, N 3, N 5 are first names for male, and the others for female. The table below shows the
popularity in increasing order per year period.

  ```
  Time Period   
  1980 - 1985   
  1985 - 1990   
  ```

  ```
  Male Names
  [ N 1, N 3, N 5 ]   
  [ N 3, N 1, N 5 ]   
  ```

  ```
  Female Names   
  [ N 2, N 4, N 6 ]   
  [ N 4, N 2, N 6 ]   
  ```

* The last name (attribute lastName) of a person is randomly selected from the values available in the
dictionary surnameByCountryBirthPlace. The procedure considers a correlation with the country
of the person.   
* The gender of a person (attribute gender) is generated randomly. The probability is 0.5 for selecting
male or female as a value.   
* The birthday of a person is a uniform random date between the 1/1/1980 and 1/1/1990.   
* A person’s email is obtained from dictionary email. Based on its popularity, each email domain is
assigned with a probability. Such probability is used to select a domain for an specific person. There
are some popular email domains such as Gmail. Top-5 email domains have the popularity scores. Others are randomly distributed.    
* The value of attribute speaks is randomly generated but there is a correlation with the person’s location.
There is a chance to have English as a foreign language.    
* browserUsed is randomly generated by selecting a browser from the dictionary browsersDic.    
* The IP address for a user (attribute locationIP is correlated with the person’s country. It uses the data
specified in ipzones files.    
* The value of the attribute isLocatedIn must be an instance of entity City (see Figure 3.1). The location
identifier is set and also the Z-order of the location by using dictionary dicLocation. The value
distribution follows the population of each country. First, a country is selected according to the
probability of the population. Then, a random city is selected.    
* The universities a person studies (studyAt.name values) are correlated with the location of the person
(i.e., property isLocatedIn). Each location has a collection of universities (see dictionary institutes-
CityByCountry). The top-10 universities will have much higher probability to be selected than the
others (by default, it is 90%). The value of the attribute classYear for relation studyAt is given by the
birth year of the person plus a random value between 20 and 25. The city of a university is determined
by the country of the person (which is determined by his/her city). That is, the city of the university
is located in the country of the person, but it does not imply that both cities are the same.    

* The companies a person works for (workAt.name values) are correlated similarly to universities a person
studies, with the location of the person. However, there is a small probability that both countries are
not correlated.    
The value of the attribute workFrom of relation workAt is given by the birth year of the person plus a
random value between 20 and 25.   
* The values for property hasInterest (i.e., tags) for a person p are generated as follows:   
  1. Select a basic (main) tag from dictionary dicCelebritiesByCountry   
(a) obtain the identifier of p.isLocatedIn   
(b) use the dictionary dicCelebritiesByCountry, get a random celebrity related to the person’s
country with a 50% probability. If there are no celebrities for the country then select a random
one.   
  2. determine the number of tags by selecting a random value between parameters maxNumTagsPerUser
and maxNumTagsPerUser.   
  3. select additional tags   
(a) get topics related to the main topic using dictionary topicMatrixId.   
(b) select a random topic in the dictionary, if the main topic does not have any related topics.   
* Likes: The number of "likes" for a specific Post is defined as a random number between one and ten.   
The persons to be related to a specific post by a "like", are selected from the list of friends of the
creator of the post.   
* Relation knows has been designed to follow a power-law distribution by using the SSJ library [5]. The
number of friends for a person is determined by function PowerDist of the SSJ library. The assigned
friendships are divided in the following fashion: 45% will be correlated by university-city data, 45%
from the tags, and the last 10% will be random. We have to note here that this is one of the most
important relationships in a social network.   
* Follows: this feature is not yet implemented.   

### Forum
Recall that each forum corresponds a user’s (i.e., person’s) wall.   
* Internally, the generator considers three types of forums: wall, photo album, and group. For each
person:   
  1. the number of "wall forums" is given by the number of months between the person’s creationDate
and the parameter endYear.   
  2. the number of "photo album forums" is a random number between 0 and 5.   
  3. the number of "group forums" is a random number between 0 and 4.    
The value of the identifier of a person’s p forum (i.e., wall) is generated by multiplying p.id by 2. The
other ones are generated sequentially after the last user wall id.   
* There are three possible patterns for the value of property title:   
(i) for the user wall the title is: Wall of [firstname] [lastname].   
(ii) for the albums are: Album [number] of [firstname] [lastname].    
(iii) for the groups are: Group for [celebrity] in [place]   
* The value for a forum’s creationDate is a random date between the person’s creationDate and endYear.   
* Relation hasModerator points to the person who is the creator of the forum. For each person a wall is
created, for each month between the person’s creationDate and endYear, a random number of album forums and of group forums are created.   
* Attribute hasTag has as value a random subset of the tags that the person knows (through relation
knows.hasInterest).   
* Relation hasMember connects a forum to a subset of the persons that the forum’s moderator knows
(through relation knows).   
* A forum is connected to a randomly generated number of posts through attribute containerOf. The
number of posts connected to a forum is a random number between 1 and 20.   

### Post
* A post’s identifier (id) is an integer, assigned in a sequential manner to a post.   
* For each user and for each month a certain amount of posts are generated as defined in the private
parameter file. The user and the generated posts are connected using the hasCreator attribute.   
* The creationDate of a post is a random date between the post’s creator creationDate (path hasCre-
ator.creationDate) and endYear.   
* The value of attribute browserUsed is the browser used by the creator of the post (path chain hasCre-
ator.browserUsed).   
* Attribute locationIP is correlated to the creator’s country but there are certain chances to have a
randomIP in the summer season and another in normal season.   
* The content of a post (attribute content) is a fraction from the abstracts of the tags available in dictionary tagText.   
* The language of the post (attribute language) exists only for text posts. It is selected randomly from
the set of languages the creator of the post speaks (path hasCreator.speaks)   
* The image file of a post (attribute imageFile) exists only for image posts. The value of the attribute is
a text with pattern “photo[number].jpg”.   
* The value for attribute isLocatedIn is the country associated with the post’s locationIP.   
* The values for attribute hasTag are selected from the list of user’s tags (through path HasCreator.hasInterest).   
Each tag has a 1/5 chance of being selected except one selected to force a non empty set. The number
of tags for a post is in the range [1, |T|] where T is the number of user’s tags.   

### Comment

* A comment’s identifier id is an integer, assigned in a sequential manner to a comment.   
* A random friend or member of the forum is selected as the creator of the comment (attribute hasCre-
ator).   
* The creationDate of a comment is a random date between the last comment of the base post creation-
Date (path replyOf.creationDate) and replyOf.creationDate + one day.   
* The value of attribute browserUsed is the browser used by the creator of the comment (path chain
hasCreator.browserUsed).   
* Attribute locationIP is correlated to the creator’s country but there are certain chances to have a
randomIP in the summer season and another in normal season.   
* The content of a comment (attribute content) is a fraction from the abstracts of the tags available in
dictionary tagText.   
* The value for attribute isLocatedIn is the country associated with the comment’s locationIP.   
* There is a probability of  1 / (|N | + 1) where N is the number of created comments, to be replies of the
original post (attribute replyOf to a post).    
* In a similar manner, there is a probability of 1 / (|N | + 1) where N is the number of of created comments, to be replies of the original comment (attribute replyOf to a comment).    

### Organization
* An organization’s identifier id is an integer, assigned in a sequential manner to the organization.   
* The type of an organization (attribute type) can be either a university or company. Organizations
(universities and companies) are generated according to the generation of persons. Specifically, to allow correlations: Person-isLocatedIn-City, Person-studyAt-University-City, Person-workAt-Company-Country.   
* The names for universities and companies are obtained from the dictionaries institutesCityByCountry and CompaniesByCountry.   

### Tag
* A tag’s identifier id is an integer, assigned in a sequential manner to a tag.   
* Tag names are obtained from the dicTag dictionary.   
* Tags are associated to tag classes (attribute hasType) through the dicTag.txt dictionary.   

### TagClass
* A tag-class has an integer identifier id, assigned to it in a sequential manner.   
* Tag-class names are obtained from the tagClasses dictionary.   
* The taxonomies of tag-classes are obtained from the tagHierarchy and are captured in the isSubClassOf attribute.   

### Place

* A place has an identifier id that is an integer, assigned in a sequential manner to it.   
* There are three types of places: city, country and continent. The countries, continents and its hierarchy
are extracted from dictionary dicLocation.txt. The cities and its hierarchy with countries are
extracted from institutesCityByCountry.txt. This extraction is done in the start-up process of
the generator creating a set of countries and cities available to be assigned. However not all of them
may be used in the generation process.   
* The names of continents, countries and cities are obtained from the dicLocation for the first two and
from the popularPlacesByCountry dictionary for the last (values for attribute name).   
* The relationship isPartOf between two places is obtained from the dicLocation and popularPlaces-
ByCountry dictionaries. It defines a hierarchy of places (i.e, London is part of UK, UK is part of
Europe) and is obtained by DBPedia.   


# Implementation

The SNDG is implemented using the MapReduce parallel paradigm. In MapReduce, a Map function runs on different parts of the input data, in parallel and on many node clusters. This function processes the input data and produces for each result a key. Reduce functions then obtain this data and Reducers run in parallel on many cluster nodes. The produced key simply determines the Reducer to which the results are sent. The use of the MapReduce paradigm allows the generator to scale considerably, allowing the generation of huge datasets by using clusters of machines.

In the case of SNDG, the overall process is divided into three MapReduce jobs. In the first job, each mapper generates a subset of the persons of the graph. A key is assigned to each person using a similarity function, which in this first MapReduce job corresponds to the identifier of the main interest (Tag) of the person. On the other hand, the value is the person intself. Therefore, the main interest assigned to each person is used to sort the key-value pairs and sent to the corresponding reducers. Then, the reducers receive the persons sorted by the main interest, and generate the corresponding edges following the windowing process described above.
In a second MapReduce job, the mappers read the persons generated in the first step and generate new key-values using a new similarity function. In this case, the similarity function is a concatenation of the university and the year where the person studied. The reducer receives the key-value pairs and generate the corresponding edges following this correlation dimension. 
Finally, a third MapReduce job is spawned, where a the key of the key-value pairs is generated randomly. Hence, the reducer generates the random edges as described in the previous section. 
This process can be successively repeated for additional correlation dimension. Finally, the last reducer generates the remaining information such as forums, posts and comments.