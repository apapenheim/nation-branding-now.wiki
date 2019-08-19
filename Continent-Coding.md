> 🚨 **This wiki is deprecated.** 🚨 Up-to-date guidelines are available on [the *NBN* documentation portal](https://nationbrandingnow.com/guide.html).

This guide will help you locate and create geopolitical entity entries within *NBN*.

## Continents

### Basic Geoscheme

The highest order of classification on *NBN* is by macro-geographical region, arranged—to the extent possible—by continent. High-level directories in this repository are named following two-letter **continent codes**:

| Code  | Continent     |
| :---: | :------------ |
| AF    | Africa        |
| AN    | Antarctica    |
| AS    | Asia          |
| EU    | Europe        |
| NA    | North America |
| OC    | Oceania       |
| SA    | South America |

The United Nations Statistics Division (*UNSD*) [M.49 coding classification](https://unstats.un.org/unsd/methodology/m49/) provides the seven-continent geoscheme utilized in this project. When in doubt, you can locate territories based on the UN standard.

### Special Cases

#### International Organizations

Global governance, however, is not strictly confined to arbitrary landmass divisions. Intergovernmental organizations with an international membership, scope, or presence require a bit more work to pin down. Some IOs, such as *MERCOSUR* or the *SAARC*, have membership exclusively within one of the seven coded divisions listed above. Entries for such organizations are placed within one of the above sub-directories and referenced in the Records listing of said continent's `README.md` file.

What about organizations with jurisdiction and membership reaching beyond (ex: the *UN*) or between (ex: the *OAS*) continents? Such entities are categorized separately, accessible from the home page via the [Worldwide](https://github.com/apapenheim/nation-branding-now/blob/master/WW/README.md) link, and relevant records are stored in a special directory:

| Code  | Classification  |
| :---: | :-------------- | 
| WW    | Worldwide (IOs) |

#### Transcontinental Countries

Some territories have boundaries either transversing continental divides, or have classifications subject to dispute. To create clear and user-friendly organization, some states may be listed in more than one region. While the *repository architecture* should always adhere as closely as possible to UN M.49 coding, it is sometimes appropriate to place state-level redirects within other continental `README.md` files.

##### Contiguous territory test

> The sun never sets on the British Empire, but the United Kingdom ![GB](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/EU/GB/GB.png?raw=true) is in Europe.

Avoid creating redirects to countries as a consequence of their *non-contiguous* overseas territories. These entities should be referenced with an independent listing ([if appropriate](https://github.com/apapenheim/nation-branding-now/wiki/Country-Classification#dependent-and-specially-administrated-territories)) or as a sub-division of the listing for the state holding administrative jurisdiction. For example: The overseas collectivity of Wallis-et-Futuna ![WF](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/OC/WF/WF.png?raw=true) can be represented in `/OC/README.md`, but Metropolitan France ![FR](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/EU/FR/FR.png?raw=true) should not.

As Egypt ![EG](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AF/EG/EG.png?raw=true) controls *mainland* territory on both sides of the Isthmus of Suez, links to the country appear on both the African and Asian `README.md` pages. Per its UN M.49 classification, however, Egypt's content is stored in the African directory `/AF/EG/*`

##### The boundary between Europe and Asia

This project accepts a more permissive classification of what may be labelled a "European" country than does the UNSD. Any country excluded from Europe in M.49, but which has [completed accession to the Council of Europe](http://www.coe.int/en/web/portal/47-members-states) is eligible to have a redirect placed on `/EU/README.md`. 

For example, the nation of Cyprus ![CY](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AS/CY/CY.png?raw=true) is considered (under M.49) to be in West Asia. Files for the country are stored at `/AS/CY/`. However, the Council of Europe counts the island nation among its member states. As readers may expect to find an entry for Cyprus at `/EU/README.md`, it is permissible to include a redirect to `/AS/CY/README.md` within the aforementioned file.

##### List of designated transcontinental countries

The following countries have been approved for cross-category linkages. 

| Flag  | Name  |
| :---: | :---- |
| ![AM](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AS/AM/AM.png?raw=true) | Armenia |
| ![AZ](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AS/AZ/AZ.png?raw=true) | Azerbaijan |
| ![CY](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AS/CY/CY.png?raw=true) | Cyprus |
| ![EG](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AF/EG/EG.png?raw=true) | Egypt |
| ![TF](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AF/TF/TF.png?raw=true) | French Southern and Antarctic Territories |
| ![GE](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AS/GE/GE.png?raw=true) | Georgia |
| ![GL](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/NA/GL/GL.png?raw=true) | Greenland |
| ![HM](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/OC/HM/HM.png?raw=true) | Heard Island and McDonald Islands |
| ![RU](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/EU/RU/RU.png?raw=true) | Russian Federation |
| ![GS](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/SA/GS/GS.png?raw=true) | South Georgia and South Sandwich Islands |
| ![TR](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/AS/TR/TR.png?raw=true) | Turkey |
