More progress today!

I've resolved 3 of the 4 listed issues.

Users can no longer attempt to run manual game analysis if no league has been selected.

Menu items that were in the league select menu are now in the correct place (in the football menu).

The import JSON function now works and the imported data can be used as scraped data is.

I have come across something strange however.

I didn't really figure out what was stopping the imported JSON data from being usable. I found that the dictionary was blank when read from another file. However, when scraped data was added to the dictionary, it could be read from all files.

I've merely worked around this for now by calling the import JSON function from the footballMenu screen. If the user goes back to the main menu and then into the football menu, imported data is lost. However, if the user opts to scrape data, this stays.

What's even stranger is: If the user scrapes data, then imports data, the imported data overwrites the scraped data. If the user then goes back to the main menu and returns to the football menu, the scraped data comes back from the dead. Spooky!

I think i'll hide this by moving leagueData = {} to the main menu function so that it forgets everything all of the time. No more haunting...