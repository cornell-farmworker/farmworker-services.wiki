The farmworker services data for the public website is currently stored and edited in this Google spreadsheet:
https://docs.google.com/spreadsheets/d/1KJyMT4qq5FTVh4kpHVz3eXegPYefD4VqI-70AInZzgs/edit?usp=sharing

The spreadsheet is viewable by anyone with the link, but can only be edited by those who have been granted "editor" status.

The "services" sheet contains information on each of the farmworker services listed on the public website.  This is the sheet that you most like want to edit to make corrections or other changes.

The "categories" sheet shouldn't need any updates unless you want to rename or reorder any of the categories or subcategories that are shown on the site.  Note that if anything is renamed in the "categories" sheet, the corresponding values in the "services" sheet will also need to be updated to match.

The spreadsheet is the "database of record" for the Farmworker Services project.  After a change is made to the spreadsheet, the data needs to be downloaded as a CSV file and then added to the farmworker-services repository on GitHub in order to update the website.  Since certain changes to the spreadsheet have the potential to break the website (for example, inadvertently deleting a column), it is a good idea to preview the changes in your own copy of the repo/website first, and only update the main repo/website once those changes have been deemed to be okay.

Below is the process that should be followed to update the public site.

# Save services.csv

First, save the data as a .csv file on your local computer:
- Select the "services" sheet
- Make sure the spreadsheet is sorted by id (ascending) -- it's okay to temporarily sort it by another column for editing, but it should always be resorted by id before exporting, as this will make it easier for GitHub to track changes
- File menu > Download > Comma-separated values (.csv, current sheet)
- Save to your computer as `services.csv` (beware that Google Spreadsheets will default to saving it with a longer filename)

# Fork the repo (if you haven't already)

Fork a copy of the github repo to our personal account (if you have not already done so):
- Log in to Github.com
- Go to https://github.com/cornell-farmworker/farmworker-services
- Click the "Fork" button (top right) and select your personal account as the owner
- From your newly-created repo, click "Settings"
- Click "Pages" in the options on the left
- Under "Branch", change "None" to "main" and click "Save" (do NOT set a theme!)
- Wait 1-2 minutes for the site to be published 
- Reload the page periodically until it says "Your site is live at ..." near the top
- Open the URL in a new tab -- it should look identical to the public website, but notice that the URL starts with your GitHub username

# Update your copy of the repo

Now you need to update the `services.csv` file in your copy of the repo:
- Go to the main page of the repo under your account -- the url will be github.com/{username}/farmworker-services (where {username} is your username)
- Click the "data" folder -- this folder should contain the old `services.csv` file
- Click the "Add file" button at top right and select "Upload files"
- In your computer's file browser, go to the folder where you saved the `services.csv` file
- Either drag `services.csv` from your computer's file browser onto the GitHub window, or else click "choose your files" to select the file
- Once it uploads, you can add a brief commit message (or accept the default "Add files via upload")
- Click the "Commit changes" button

# Check your copy of the website

Give it a minute or so, then reload the webpage that has your copy of the website.  If you need to find it again:
- Click "Settings" at top
- Click "Pages on the left
- Look for "Your site is live at ..." followed by the link -- open it in a new browser window

If the site loads but does not display the data points, then there is an error in the sheet.  Check that all rows have a unique id number, and all rows have a number in both the `latitude` and `longitude` column.  If there is no physical location (for example, a phone hotline), enter zero in those columns.

# Make a pull request

Once you are sure that the changes to your copy of the website is working as intended, you'll want to move your changes to the main website.  Rather than "pushing" your changes, you'll request that your changes get "pulled" into the main site.

- Go to the main page of the repo under your account -- the url will be github.com/{username}/farmworker-services (where {username} is your username)
- Near the top of the page it should say something like "This branch is X commits ahead of cornell-farmworker..."
- Click the "Contribute" button to the right of that message, then click the "Open pull request" button
- You'll see a summary of the changes.  If it looks correct, click the "Create pull request" button
- Add a brief title (something like "updated URLs", or "Tompkins County" is sufficient, since we can always see exactly what changed)
- Click the "Create pull request" button

One the pull request is created, other editors may be automatically notified, and can review and approve your request.  Any open pull requests will also appear under the "Pull requests" tab at the top of the page.

# Approving a pull request

Many projects follow a convention that someone other than the creator of the pull request should approve the pull request.  It can help to have another set of eyes to make sure that the changes look good.  However, for trivial changes or quick updates, sometimes people do approve their own requests and it is not a problem.

To approve a pull request:

* Go to https://github.com/cornell-farmworker/farmworker-services/pulls
* Select the pull request
* Review the changes -- you can click "Files changed" near the top to see exactly what parts of what files were changed
* If the changes look good, go back to the "Conversation" tab near the top
* Click "Squash and merge" ("squash" means that even if the pull request contains multiple changes that were committed separately, we'll treat them all as a single change for purposes of version history)
* You can update the comment and description if desired, or just accept as is
* Click "Confirm squash and merge"

After a 1-2 minutes, the public website should reflect the changes:
https://cornell-farmworker.github.io/farmworker-services/

If at first you don't see the changes, be patient and reload the page periodically.