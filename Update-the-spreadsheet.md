The farmworker services data for the public website is currently stored and edited in this Google spreadsheet: https://docs.google.com/spreadsheets/d/1KJyMT4qq5FTVh4kpHVz3eXegPYefD4VqI-70AInZzgs/edit?usp=sharing

The spreadsheet is viewable by anyone with the link, but can only be edited by those who have been granted "editor" status.

The "services" sheet contains information on each of the farmworker services listed on the public website. This is the sheet that you most like want to edit to make corrections or other changes.

The "categories" sheet shouldn't need any updates unless you want to rename or reorder any of the categories or subcategories that are shown on the site. Note that if anything is renamed in the "categories" sheet, the corresponding values in the "services" sheet will also need to be updated to match.


# Updating an existing service

To make an update to a service that is already on the website (for example, updating the hours or the service's website URL) you'll need to find the corresponding row in the spreadsheet, using the `id` number that appears at the end of the URL when viewing the details of the service on the public website.  For example, if the URL is `https://cornell-farmworker.github.io/farmworker-services/#en/loaves/554`, then the `id` is 554.

Look for the `id` number in the `id` column in the spreadsheet.  (Don't get confused by the Google spreadsheet row number, which is just to the left of the `id` column!)


# Adding new services

To add a new service:

* Use one of the blank rows at the bottom of the spreadsheet, or add new rows if needed.
* Add an `id` that is one larger than the last `id` in the sheet.
* Add all the information that is available.
* To find the `longitude` and `latitude` coordinates for an address, use the "geocoding" sheet:
  * Copy/paste or enter the address information into the geocoding sheet
  * The longitude and latitude values should appear within a few seconds
  * Copy the two cells containing the coordinates
  * Go back to the `services` sheet, go to the `longitude` cell for the new service
  * Right-click > Paste special > Values only


# Deleting services

If a service is no longer available, delete the whole row to remove it.  Do **NOT** try to reuse the `id` value for a different service.


# Helpful hints

When making edits to the data:

* Be careful!  Only change what you mean to change.
* Beware copying and pasting text from a website!  Always paste as plain text to avoid ending up with a mix of fonts, sizes, and colors in the spreadsheet.  So, rather than typing CTRL-V, right-click the cell and Paste Special > Values only
* Avoid leading and trailing spaces (which often happens when copy/pasting)
* Use consistent capitalization, especially in the category and subcategory values.  Capitalize the first letter only, for example "Affordable housing".
* Some columns have English and Spanish versions.  For example, `hours-en` (English) and `hours-es` (Español)
* Be very careful when using search-and-replace to make bulk changes in the spreadsheet, and review each change.