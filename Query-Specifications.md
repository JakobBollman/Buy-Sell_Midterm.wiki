# Some thoughts about query structure:

LISTINGS
- The listings table has a 'status' field, that is set to active by default. 
 - Users can delete their own listings, which will be a button that sends a query which changes the status to 'deleted'. 
 - The query to show all of a users listings, the "my listings" page button, should SELECT * FROM listings WHERE user_id = the user ID cookie, regardless of the status of the listing. We can use CSS to show a 'deleted' banner on listings with status 'deleted'. 
 - The query to show all listings on the main page, on favourites, or on a different users profile page (if we create this), should filter out listings with a status of 'deleted'. 
 - That way if an owner deletes a listing that is on someone's favourites page, it will be removed. 


- If a user tried to enter the direct 'url' for a listing with a status 'deleted', the site should give them some kind of error/redirect to the main page. 
- If a user tries to enter the direct 'url' for a deleted listing that THEY OWN, maybe they should get to see the 'single item' page for that listing, including a deleted banner. 

