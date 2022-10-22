# Overall Road Map

## User Stories: 

Users can go to our website to browse listings for things they want to buy, bid, and communicate with the seller. 

Users can create an account in order to post their own listings. 

Users should be able to edit Active listings. 

Admin users can mark their listings as sold, as well as delete listings. 
 - Deleted listings won't be deleted from the database, just have a status updated to "deleted" or something. 
 - Users should be able to see their own deleted listings. 

## Features:
- Possibly single page, possibly multi page.
- Comments under each item as method of communication. 
- Maybe click to expose the full comments on a single item. 

- Search bar
- Should have various filters, depending on what we sell, including "price". 
- Users can mark something as a "favorite" and do something to list only the favorites

## Resources:

- Users (admin, browsers)
- Listings
 - Comment_id (references comment table)
 - sold status
 - price
 - seller (which I guess is user_id)
 - 

- Comments on listings


## Stretch Ideas:

- Profiles? 
 - Maybe we show the seller username on their listings, and you can click a seller to see all of their listings. 
 - Users looking at a sellers profile can see the SOLD items, but not the deleted items. 
 - Sellers looking at their own profile CAN see deleted listings. 
