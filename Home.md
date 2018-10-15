# Getting Started

Getting started with bookmarks, in 2 staps

## Create a bookmark file

    create bookmarks.ttl in your solid public folder

The file should be empty

## Create a type index

    open /settings/publicTypeIndex.ttl

add the following entry

```
<#Bookmark> a solid:TypeRegistration;
    solid:forClass bookmark:Bookmark;
    solid:instance </public/bookmarks.ttl> .
```