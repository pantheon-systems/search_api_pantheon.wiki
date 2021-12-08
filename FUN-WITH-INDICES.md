# Fun with Indices

### REQUIREMENTS

* A local development environment as described by the 
  [LOCAL DEVELOPMENT ENVIRONMENT](LOCAL-DEVELOPMENT.md) docs page.


## SETUP

1. Navigating to 
   [Configuration ➡️ Search ➡️ Search API](http://localhost:8080/en/admin/config/search/search-api).
   Clicking on "Pantheon Search" allows us to view the settings.

   ![Simple Content Index](images/screen_shot_search_api.png "Simple Content Index")

2. Clicking on the PANTHEON_ADMIN tab gives us access to all 
   the current configuration files on the server, including
   synonyms, stopwords, accents, individual language versions 
   of those files and the schema.xml and supporting files.

   ![Search Admin](images/screen_shot_search_admin.png "Search Admin")

3. Let's update these config files to the latest version by 
   **clicking "Post Solr Schema"**. You should be rewarded
   with a "solr schema updated". When updating the schema locally, 
   it will post schema to the local docker instance.
   When on the pantheon server, it will post the schema to pantheon search.

   ![Search Admin](images/screen_shot_search_post_schema.png "Search Admin")


## A simple content index

1.  Navigate to 
    [Configuration ➡️ Search ➡️ Search API](http://localhost:8080/en/admin/config/search/search-api)
    and click "Add Index".

    ![Add Index](images/screen_shot_search_add_index.png "Add Index")

2.  Call this "Simple Content Index". Check the datasource "Content", 
    and ensure it's enabled and using the
    "Pantheon search" server. Click "Save and 
	add fields" at the bottom of the page.

    ![Simple Content Index](images/screen_shot_content_index.png)

3.  On the "Fields" admin page, click "add fields".

    ![Simple Content Index](images/screen_shot_add_fields.png)

4.  Add a "rendered content" field, configuring the field to
    render content using the "search index" display.

    ![Add Rendered HTML Field](images/screen_shot_rendered_html_field.png)

5.  Add a "URL" field, configuring the field use an absolute URL.

    ![Add a URL field generating an absolute URL](images/screen_shot_absolute_url.png)

7.  Add the "body" field. It will duplicate data we're already indexing, 
    but there's a reson we're adding it.

8.  When you return to the fields admin page, you will have to refresh 
    to see your added fields and you will be notified that you have 
	unsaved changes. Save your changes.

    ![Add a URL field generating an absolute URL](images/screen_shot_unsaved_changes.png)

9.  Change the field type of "body" from "fulltext" to "spellcheck". 
    This will aggregate every indexed 
    word so we can suggest alternate spellings 
	when the results are returned.

11. Create asn excerpt. Under the "processors" tab choose "Highlight" then configure it 
    at the bottom of the page to "always" returning highted fields. Check the "create Excerpt" 
    and exlude any field that is not "rendered item".

12. Save your changes to the index and reindex the content from the "view" page.


## ReIndexing content

1. On the VIEW tab, drupal will show you a graph of how much of 
   your content is indexed. Right now it should be zero.
   If it's not zero, Clear the content out of the index and then 
   "index now" until the graph is at 100%.


## A simple search page

1. Navigate to 
   [Configuration ➡️ Search ➡️ Search API Pages](http://localhost:8080/en/admin/config/search/search-api-pages).

2. Choose "Add Search Page".

3. Title your page "Simple Content Search" and choose 
   the **SIMPLE CONTENT INDEX** you created in the previous section.
   Click "Next".

4. Seat up the search page to search rendered output and give 
   it a path of "simple-search". The Parse mode
   should be "direct query" and it should display content in 
   "Search Result highlighting input". The field it searches
   should be "rendered html output".

   ![Search Api Page Configuration](images/screen_shot_search_api_pages.png)

5. Navigate to [Simple Search Page](http://localhost:8080/en/simple-search) and searching to "thai" 
   should bring back at least one result.


## Boosting newer documents

1. Navigate back to your
   [Simple Content Index](http://localhost:8080/en/admin/config/search/search-api/index/simple_content_index/edit)
   Edit the list of fields and in the content section add a "Authored On/Created" 
   and "Changed" date fields.

2. On the "Processors" tab check the "Boost more recent dates" box. 
   At the bottom of the page will be a config tab for
   for the processor and under each "created" and "changed" will be 
   an opportunity to give more weight to newly-created
   documents. Change the boost to newer dates to a value of "5.0" each and save.

3. Whenever the field list changes, you will need to reindex content before searching. 
   Follow the directions above to reindex content.


## Autocomplete

1. To add Autocomplete to the simple search page, navigate to your
   [Simple Content Index](http://localhost:8080/en/admin/config/search/search-api/index/simple_content_index/edit)
   select the "autocomplete" tab and check the box beside the 
   Simple Search page and save. Clearing the drupal cache and
   returning to the simple search page, you will notice that 
   the search field auto-completes suggestions now.


## A simple View-based search page

This tutorial makes the assumption that you have a working knowledge of views and creating them in Drupal.

Create a new view for your search index with a "page" display, making sure of the following:

1. The view should be querying the content index you created. Indicies will have the word 
   INDEX in the source's title. In this case, it's called "Index simple content index".

2. The index should return a list of fields and choose the field that is an 
   excerpt highligting the query

3. Sort the results by RELEVANCY in DESCENDING order.

4. Make sure, until we get it returning what we want, that the results are not cached.

5. Be careful with languages. Languages and search don't always work like you think they do. If 
   you're not getting any search results, try adding your site default language to the search URL.
   
TBD: Spellcheck, edisMax, and More Like This

