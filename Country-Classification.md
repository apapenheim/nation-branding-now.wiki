> 🚨 **This wiki is deprecated.** 🚨 Up-to-date guidelines are available on [the *NBN* documentation portal](https://nationbrandingnow.com/guide.html).

This guide will help you find, name, and otherwise play with polities on *NBN*.

## Working with Countries

Within *NBN*, there are three second-level entities you are likely to search for:
* Internationally recognized sovereign states
* Dependent and specially administrated territories
* States with limited diplomatic recognition

### Internationally Recognized Sovereign States

Country coding in *NBN* follows the [ISO 3166-1 alpha-2 standard](https://www.iso.org/iso-3166-country-codes.html). Sovereign states with a 3166-1 code should be referenced as two-letter sub-directories within the appropriate continental directory. (See [this page](https://github.com/apapenheim/nation-branding-now/wiki/Continent-Coding) for guidance on continent coding.)

### Dependent and specially administrated territories

Many overseas territories have an associated ISO 3166-1 code. For example, the overseas department of Martinique ![MQ](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/NA/MQ/MQ.png?raw=true) is designated `MQ`. It is acceptable to create second-level entries for such regions. Other (typically small) dependencies, such as Akrotiri and Dhekelia, will lack a 3166-1 code. In this case, Akrotiri's entry would be placed subordinate to the `GB` entry, and should not be directly included in any continental listings.

### States with Limited Diplomatic Recognition

Some areas, such as the region of Taiwan and surrounding islands, lack full diplomatic recognition but *do* carry ISO 3166-1 codes. It is permissible to instantiate listings to these places off of the continental `README.md`. Regions lacking both an ISO 3166-1 code and broad-based international recognition, such as the self-proclaimed state of Transnistria, should be approached with caution. Subject to future revision, such listings should be placed subordinate to the jurisdictional authority recognized by the United Nations over the disputed region. (In this case, within Moldova's listing.)

#### Advisory Note

Without prejudice to positions on status, and in line with UNSCR 1244 and the ICJ Opinion on the Kosovo Declaration of Independence, the Republic of Kosovo ![XK](https://github.com/apapenheim/nation-branding-now/blob/master/images/FlagKit/EU/XK/XK.png?raw=true) may be represented with the widely-implemented provisional ISO 3166-1 code `XK`.

## Naming Conventions

Territorial names are standardized to the most recent publication from the [United Nations Group of 
Experts on Geographical Names](https://unstats.un.org/unsd/geoinfo/ungegn/default.html) (*UNGEGN*), currently [E/CONF.101/25](https://unstats.un.org/unsd/geoinfo/ungegn/docs/10th-uncsgn-docs/econf/E_CONF.101_25_UNGEGN%20WG%20Country%20Names%20Document.pdf). Toponymy is a tragically politicized endeavour, and no standard selected will satisfy all parties. For the sake of consistency, please make every effort to use the UN guidelines when making changes to the repository.

# A Final Notice

The delegation of countries or areas to specific groupings is for coherence, convenience, and consistency. On the part of both *NBN* and its contributors, it implies neither any assumption regarding political or other affiliation of countries or territories, nor any statement or endorsement to any extent and of any kind as to territorial sovereignty. While conversations regarding toponyms and status are important (*words matter!*), this venue is most emphatically not a theatre for such wars of attrition. You are free to open an issue here, but it behooves you to be mindful of the fact that this is both *not* the United Nations, and not a forum for exsanguination *over* the United Nations.