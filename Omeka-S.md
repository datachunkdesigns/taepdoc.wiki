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

Navigate to[ http://edisondigital.rutgers.edu/admin](http://edisondigital.rutgers.edu/admin) to log in. You will use an email address and password that is assigned to you by a DH specialist or IT staff.

This is the admin screen which is loaded once a user logs in. On the left is a navigation pane, and on the right is your Admin Dashboard. The navigation pane includes a way to search all items and configure each of the components of Omeka-S including sites, items, item sets, users, modules, and site settings. 

The descriptions below correspond to the primary sections on the navigation pane that you will be using.


**Sites** - Clicking on this will open a page that lists the “sites” associated with the collection. Sites are the public facing parts of the collection. From here, you can access and edit existing sites and create new sites. See Managing Sites. 

**Resources > Items** - Here you will find all metadata records that exist within the Omeka-S site. These records may have been imported from the legacy system, or manually created by TAEP staff. The record can simply be a metadata record, without any attached images or other media. However, in the digital edition the majority of records are built around an image which is described by the metadata.

**Resources > Items > Media** - Here you can find all media (JPGs, PDFs, etc.) that have been loaded to the system. It is not possible to upload a file without a record, and TAEP does not maintain image-level metadata. Therefore, the primary screen to manage records is Items.

**Resources > Item Sets** - Item sets are collections of items, which in the TAEP collection corresponds to a “folder”. All item sets should have at least one item in them. Item sets have their own metadata record, separate from the metadata associated with each individual item.

**Resources > Resource Templates** - A resource template is a set of  pre-defined Properties to guide Item creation and the interpretation of Properties.

**Admin > Users** - This area lets you see all user accounts, create new accounts, and reset passwords. Depending on circumstances, you may not have access to this area.

--


</div></b>
--


</div></b>
</div></b>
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