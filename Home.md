# Getting Started

Getting started with bookmarks, in two steps

## Navigate to your settings directory

    open /settings/publicTypeIndex.ttl

## Create a type index

add the following entry

```
<#Bookmark> a solid:TypeRegistration;
    solid:forClass bookmark:Bookmark;
    solid:instance </public/bookmarks.ttl> .
```

Now your bookmarks will be stored in `/public/bookmarks.ttl`