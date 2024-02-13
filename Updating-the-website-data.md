# How to update the farmworker-services data

The data is currently stored and edited in this Google spreadsheet:
https://docs.google.com/spreadsheets/d/1KJyMT4qq5FTVh4kpHVz3eXegPYefD4VqI-70AInZzgs/edit?usp=sharing

Edit access is limited to those who have been granted "editor" status.

The website uses local copies of the "services" and "categories" sheets that have been saved as CSV files and added to the github repo (repository).

The "categories" sheet shouldn't need any updates unless you want to rename or reorder any of the categories or subcategories that are shown on the site.  Note that if anything is renamed in the "categories" sheet, the corresponding values in the "services" sheet will also need to be updated to match.

The "services" sheet is more likely to received periodic updates.  Whenever changes are made, the following process can be used to update the site.

Save the data as a .csv file on our local computer:
  - Make sure the spreadsheet is sorted by id (ascending) -- this will make it easier to track changes
  - Select the "services" sheet
  - File menu > Download > Comma-separated values (.csv, current sheet)
  - Save to your computer as `services.csv`

Fork a copy of the github repo to our personal account:
  - Log in to Github.com
  - Go to https://github.com/cornell-farmworker/farmworker-services
  - Click the "Fork" button (top right) and select your personal account

Preview the website from your copy of the repo:
  - Once your repo is created, click "Settings"
  - Scroll down to "GitHub Pages"
  - Change "None" to "main" and click "Save" (do NOT set a theme!)
  - Scroll back down to "GitHub Pages" and look for where it says "Your site is ready to be published..."
  - Open the URL in a new tab
  - It may take a minute for the site to be ready.  Reload until it works.

Update the `services.csv` file:
  - Switch back on the github tab, click the "data" folder
  - In your computer's file browser, go to the folder where you saved the `services.csv` file
  - Drag `services.csv` onto the github window (your web browser)
  - Once it uploads, click "commit changes"
  - Give it a minute or so, then reload the website.

If the site loads but does not display the data points, then there is an error in the sheet.  Check that all rows have a unique id number, and all rows have a number in both the `latitude` and `longitude` column.  If there is no physical location (for example, a phone hotline), enter zero in those columns.

# TO DO

- [ ] Transfer ownership of the Google spreadsheet to Amy or Kristen


