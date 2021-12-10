[Home](./HOME) | [Best Practices](./BEST-PRACTICES) | [Fun With Indices](./FUN-WITH-INDICES) | [Installation](./INSTALLATION) | [Jargon](./JARGON) | [Local Development](./LOCAL-DEVELOPMENT) | [Processors](./PROCESSORS) | [Troubleshooting Indices](./TROUBLESHOOTING-INDICES)


# Processors

Processors are used by Drupal to alter the index and to deal with Drupal's data ideosyncracies. As
such there are many processors which are not necessary because the server itself solves the problem
in a more graceful way, leaving the drupal server free to worry about other things.

Processors marked with "IT IS RECOMMENDED NOT TO USE THIS PROCESSOR WITH THE SELECTED SERVER" should
not be used because the solr server has a better way of handling the problem.

| Boost more recent dates                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| In order to "boost more recent dates" you have to have an indexed "date" field in your list of Solr Fields. Add the "authored on/created" field in the "fields" tab and be sure the "type" of the field is set to "date". Once you go back to the processors tab, you will see that that field is now in the "processor settings" area at the bottom of the page and you may choose the amount you can "boost" it. A good place to start is "1" meaning newer dated articles will get counted only SLIGHTLY more heavily than older ones. Increase the boost to fit your search needs. |

### Content Access

Many websites have content that is restricted to specific users or user roles. If you have a site that is browsed
by primarily anonymous users and all your content is freely available to anyone, you probably don't need this
processor.

### Double Quote Workaround

Only use this if you're having issues with double quotes in your search results. Make sure you limit its function
to search fields that will actually have quotes in them. don't use it on URL or tag fields.

### Empty Status

Most of these processors exist to fix a problem with the toxic interaction of drupal modules producing an undesired
effect on the search results. In this case, the "workflows" module has produced content that has been flagged as
"published" but in fact does not have a `entity.status=true` published status in drupal. If you don't use workflows or any
way other than the content "published" checkbox, you probably don't need this processor.

### Highlight

This processor puts `<strong>` tags around the portion of the search result that mandated it's inclusion in the
query results.

### HTML Filter

This filters out irrelevant `<div>` and `<span>` tags so if you search for the word "span" your results will be
correctly relevated.

### Ignore Case

Ignore case should not be used with Solr8.

### Ignore Characters

### Number Field-based boostring

### Regular expression based replacements

### Reverse Entity References

### Role-based access

### Solr Dummy Fields

### Stemmer

### Spellcheck or "Did you mean?"

1. Add the search_api_spellcheck module

2. Aggregate all of your body fields into a single field and call it `spellcheck`. This will give you one field with
   a single instance of every word in the solr database.

3.

### Stopwords

### Tokenizer

### Transliteration

### Type-specific boosting
