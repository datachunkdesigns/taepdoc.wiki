## Omeka-S Manager Description 

> e.g. Digital Humanities Specialist
> e.g. Metadata Manager

> What tasks does the manager do?
> What prior knowledge should they have?

> 10/1 Looking for prior emails with Joan’s job description

***

## Introduction to Omeka-S 

Omeka-S is a free, open source digital library platform that allows users to browse and search digital collections. It also facilitates the creation of digital exhibits. You can read more about it at https://omeka.org/, and read the user manual at https://omeka.org/s/docs/user-manual/. 

The Edison Papers uses Omeka-S to create a centralized digital library of all items associated with the project, currently ~154,000 documents that have been indexed over the past 30 years by project staff. The Omeka-S site is referred to as the “digital edition”. In comparison, the original technology used to create the collection was microfilm, so there is a “microfilm edition” which is now available in PDF format on Archive.org, and is being integrated into the Omeka-S site. There is also a “book edition” in which a small subset of documents from each time period are selected and described in book format. 

Within Omeka-S, an item is a record that contains metadata as well as associated media, most commonly JPG and PDF files.  Item sets at their core are the same as an item - a metadata record. In this case however, the metadata record describes the “set” or “collection”, and you associate one or multiple items with the item set.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-d9293b25-7fff-7474-7d2f-16a4db7944d8"><div dir="ltr" style="margin-left:0pt;" align="left">

Omeka-S term | TAEP term | Format / note
-- | -- | --
Items | Documents and “books” of various types | JPG
Item sets | Folders, targets, collections | A group of Omeka-S items

</div></b>

The basic pattern of a digital library is a group of items organized into collections (aka item sets). When this pattern gets translated to archives, the use of item sets becomes more fluid and less clear. And though it is possible to build structured hierarchies using item sets, that is not the default behavior of item sets, so it requires extra thought and configuration to use in this way.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c3b2462a-7fff-c55c-a6c3-0c10a9a9b590"><div dir="ltr" style="margin-left:0pt;" align="left">

Item record | Public/private setting | Can be part of multiple item sets | Can be part of multiple sites | Assigned site resources
-- | -- | -- | -- | --
Item |   | Item Set | Resource | Site

</div><br /></b>
In order for a particular item to show up on a particular site, the record must be public, and must be classified in a way that matches the search filter that is set for a particular site in Omeka-S. For example, the filter might be &ldquo;all items that have Resource Class = Text&rdquo;, as in the screenshot above.For more information about sites, see Managing Sites.


***

## Introduction to Admin Dashboard 
## Managing users 
### Adding a user to the system 
### Resetting passwords 
## Managing items 
### Viewing all items 
### Viewing media associated with an item 
### Editing item metadata 
### Adding or replacing media in an item 
### Item titles 
### Creating a new item 
## Managing media 
### Viewing media associated with all items 
## Managing item sets 
### Viewing all item sets 
### Viewing items associated with an item set 
### Editing item set metadata 
### Adding items to an item set 
### Item set titles 
### Creating a new item set 
## Managing sites 
### Viewing all sites 
### “Main” site 
### Exhibits 
### Using sub-sites for special collections 
## Modules 
### Installed modules 
### Adjusting configuration 
## Images 
### Image preparation & processing 
### Bulk import of images 
## IIIF 
### Manifests 
### Viewers 