A **Facet** is a particular version of a story. For example, if the idea of a story is covering a wildfire, a facet of that story would be a web article about the wildfire, a radio host wrap about the fire and/or a photo slideshow. Each version of the story is a facet. 

---

**Facet Use Case**

***Facet: TK***

TK

**Considerations**
TK

There are some questions to be more fully explored around:
TK

---

**Fields**

***System completed | The user does not enter the values for these fields.***

owner
- The user that created the facet.

`owner = models.ForeignKey(
        User,
        related_name='facetowner'
    )`

organization
- The organization that owns this facet.

original
- True or False of whether this facet was originally created by a user of the organization.

creation_date
- The date and time the facet was created.

***Default | All facets have these fields available in the UI***

story
- The story that the facet is associated with. Facets are always connected to one story.

title
- The publishable title of the facet.

editor
- The user(s) responsible for editing the facet.

credit
- The users that should be the publicly listed credit for the facet.

team
- All users that participated in the creation of the facet.
- Will require renaming from contributor to team in Facet and FacetContributors to FacetTeam.

description
- Internal use description for a Facet.

content
- Primary content of the facet like article text, radio script, etc.

status
- The current status of a fact.
- Draft, Pitch, In Progress, Edit, Revision, Needs Review, Ready

edit date
- The date and time the facet is due for editing.

run date
- The estimated date and time the facet will be published on its respective platform.

updates or corrections
- Text commenting regarding any updates or corrections made to the facet.

keywords / tags
- List of keywords for returning the facet in search or for later classification or grouping.

graphics
- Images associated with the facet. These assets will be published.

documents
- Documents associated with the facet. These assets will be published.

audio
- Audio associated with the facet. These assets will be published.

video
- Video associated with the facet. These assets will be published.

***Additional***

- slug
- excerpt
- dateline
- share note
- topic code
- content license
- wordcount
- length
- related links
- github repo link
- sources

***Web***

- pull quotes
- embed links

***Audio***

- edit notes
- guests
- pronunciation guide

***Print***

- pull quotes
- sidebar

***Video***

- producer
- series title
- episode title/subtitle
- episode number
- rights
- guests
- logline
- tape datetime
- sponsors
- distribution
- locations
- pronunciation guide
