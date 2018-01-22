# Technical recommendations - Challenge UN

## Context
AgoraSoft is a multi-database, multilingual CMS developed in PHP, based on the Templeet, Sencha ExtJs and Twitter Bootstrap frameworks.
It can be used independently or implemented as part of a network such as Construction21, an international network on green building, built around a central, international platform in English (star structure).
The network is uniform in structure, i.e. the functionalities (modules, listed below) are deployed over the entire network. Consistency makes it possible to perform data sharing between the platforms. Each content can be translated from its original language into English to be visible on the central platform. Translated content from one platform is also visible on each of the other local platforms.
A member account provides access to the entire network or part of it. A member can register from a local platform or from the central platform. Identification can be carried out anywhere on the network, but the member data are on the central platform.

Advantages: 
*  Customization by country in the language of that country
*  Can be deployed (duplicated in different areas) with local specifics taken into account (by keeping a similar structure)
*  Rapid data extraction across the network

 Disadvantages: 
*  Little centralized management
*  No global extraction of native languages
*  Duplication of user data
*  Update of heavy data models
*  Limited ACL management

 Examples of modules:
*  Automatic notification tools
*  News, event, headline manager
*  Training manager, Training organizations
*  Static page manager
*  User, organization, network, manager
*  Homepage manager
*  Competition module (for case studies)
*  FAQ
*  Advertising management
*  Incoming data flow management (media partnerships)
*  Form Builder (used for case studies)
*  Comment management
*  Activity reporting tools (user & administrator)
*  Document management
*  Social module based on Elgg

## Next-generation software solution
Aim: Produce a CMS-type software solution as part of a network of multilingual platforms that can be defined according to language, country, regional or thematic criteria. The topology of the platform network must allow for centralized information management and efficient access to information, given that data can be hosted in different places in Europe, South America, Asia, etc. 
Three different aspects of the software solution will need to be worked on. The first aspect will be to define a process for generating data patterns based on form builders, which will make it possible to create all types of content (portals, news, case studies, organizations, etc.). The point of this is twofold: to facilitate the deployment of new solutions and to facilitate future changes to existing models. The second aspect concerns the definition of a network architecture and the design of the information extraction and information publishing processes, given that it will be necessary to provide quality access to information that can be distributed over the whole network, and globalize the management of information (consulting in the front office and administration in the back office). The third aspect is the management of user interfaces to allow everyone to have a custom interface based on their preferences and profile.

Examples of possible extractions: 
*  All content by type, in French for exposure on a French-speaking portal.
*  All content about low carbon, no matter what the language. 

The software solution developed will be tested as part of the Construction21 project by integrating the configuration of case studies from different countries into different languages to generate a multilingual case database.

## Architecture
This involves defining a topology for the platform network and developing the access, modification and publication functionalities according to the related imperatives. We have currently been looking at two architectures: 
the star network where we would have a master server and client servers or the mesh network where all information is distributed. A hybrid version of the architecture could be considered given that the two above architectures have their advantages and disadvantages and your choice will need to be justified.

1 / The data
The data we are dealing with are essentially located in a region and characterized by a set of attributes reflecting this region, for example a building case study (C21) is, among other things, characterized by regulations from the region. The proposed architecture will have to take into account the spatial dimension of the data and the network. This spatial aspect also means specific language(s) to express it, and this multi-lingual aspect must be maintained. 
The data will be hosted on different servers to optimize access for countries (e.g. China) The use of a CDN may be a solution for the optimization of loading assets.

2 / Characteristics of a portal
A portal can be defined in several ways and will have a configuration interface from the back office manager.The criteria selected are: 
*  One or more languages
*  One or more countries
*  One or more keywords
*  A set of users

Creating a portal will involve one or more types of criteria mentioned above to initialize the extraction engine and will also use a form builder for its categorization.The creation of a portal implies that it will be recognized by the others in order to extend the data area and recognition of the language.

## Data model
The current data model does not easily allow changes to be made to the data architecture. A new data model would make it possible to adapt architectures without any technical development to more easily adapt to new regulations, for building case studies, for example. For this, the idea would be to be able to create data types via an interface (e.g.: of the building case study type) that would be defined in a non-exhaustive way by a number of fields categorizing it (based on a form builder). In this way it would be possible at any time to develop it. Modification to the data model will result in network-wide modification of similar models: in our example, case studies.

Developed in MVC form, both controller and view will be modified automatically. The view will depend on a template that can be defined separately.

The form builder will have to propose all the types generally used (text field, date field, multi field, web editor, auto completion, combo box, etc.)

Examples of libraries available in Open Source:  
For react: https://github.com/mozilla-services/react-jsonschema-form  
For angular: https://github.com/json-schema-form/angular-schema-form

Qualification of the data :
*  Language (not required for untranslated content)
*  If requires a translation
*  An owner (user, group of users, no-one, everyone)
*  Access: (public, user group, manager,no-one, everyone)
*  Activation period
*  Other?

Multilingualism:
Management via a YAML file will be used to set the dictionaries
A breakdown by type may be proposed to simplify online management.

As part of the application on the Construction21 project, a data architecture for building case studies will be provided via a spreadsheet in order to parameterize the model.

## Management
A back office interface will allow the creation of data models and portals, user management, ACL management (by language, country and keyword), and data management (case studies), via a publication, moderation and translation interface (languages identified on the network)

## Implementation
Features deployed:
*  Creation of several portals via the back office.
*  Back office management (portals, members, data types - case studies in this example but may include news, organization when new types are created)
*  An automatic translation interface assigned to the data types (case studies in this example, it being possible to modify the translation)
*  A registration interface
*  A user preference management interface (defined via the form builder)
*  A front office case study publishing interface for users.
*  Portal homepage and member custom page (case studies extracted depending on criteria)

Import of current data (case studies) on the initialized portals which will be supplied via a spreadsheet for the 4 portals mentioned below)

Expected deliverables:
A finalized version of a network of platforms including:
*  1 international portal in English, 1 French portal, 1 Moroccan portal, 1 Spanish portal.   (As portal definition is dynamic, we will limit ourselves to 4 portals for the demonstration)
*  Proposal of a UI with an optimal UX
*  Justification of the defined models
*  Justification of the architecture
*  Commented code 

## Technical specifications (recommendations)
Requested technologies (in their latest version): 
Back: Laravel or Symphony PHP Framework  
Front: Angular or ReactJs  
Data: MariaDb or otherCSS: Bootstrap, UIkit or other (responsive)



