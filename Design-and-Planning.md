## Document Revision History

Rev 0.1 2019-10-19 - Working version

## System Architecture

## Design Details

### Database Schema

### View

#### Component

#### Actions

### Services

### API

| Model | API | GET | POST | PUT | DELETE|
|-------|-----|-----|------|-----|------|
|User|/login|X||X|X|
||/logout|X||X|X|
||/signup|X|Create new user|X|X|
|Outfit|/outfit|Load all outfits of the logged-in user|Create new outfit|X|X|
||/outfit/:outfit_id|Get detail of selected outfit|X|Edit selected outfit information|Delete selected outfit|
||/outfit/:outfit_id/item|Get item list of selected outfit|Create new item for selected outfit|X|X|
||/outfit/:outfit_id/:item_id|X|X|Edit selected item in relation to the selected outfit|Delete selected item from selected outfit|
|Item|/item/:item_id|Get detail of selected item|X|Edit selected item information|Delete selected Item|
||/item/:item_id/outfits|Get outfits that contain the selected item
|Tag||||

## Planning

### Implementation Plan
|Page|Feature|

### Testing Plan
* Unit Testing
* Functional Test
* Acceptance & Integration 

### Deployment

